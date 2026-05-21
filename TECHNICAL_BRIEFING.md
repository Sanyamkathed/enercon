# Technical Briefing — Enercon Wind Farm Data Pipeline
**Audience:** Data engineer with no prior access to the EnerconDataVisualized repository  
**Project:** EnerconDataVisualized — Location 3271, 12-turbine wind farm  
**Date:** May 18, 2026

---

## 1. What System Generated These Files?

The data originates from **Enercon's proprietary SCADA historian**. Enercon is a German wind turbine manufacturer; their monitoring system exports telemetry using **dBASE III** as the underlying binary container format. All file extensions described below (`.wfd`, `.wsd`, `.ucd`, etc.) are Enercon-specific **file type labels** wrapping that standard dBASE III structure.

> There is no publicly available vendor SDK or documented API for these files. The parser was reverse-engineered from the binary format.

---

## 2. File Extension Inventory and Purpose

### Telemetry Files (actively parsed)

| Extension | Full Name (inferred) | Content | Status |
|-----------|----------------------|---------|--------|
| `.wfd` | Wind Farm Data | 15-minute turbine telemetry for all 12 WTGs — power, wind speed, energy counter, reactive power, nacelle position, work hours | **Parsed** |
| `.ucd` | Unit Connection Data | 15-minute substation/grid-connection measurements — active power, reactive power, power factor, frequency, 3-phase voltages, import/export energy counters | **Parsed** |
| `.wsd` | Wind Status Data | Met-mast or turbine-level status/state data — 15-minute intervals | **Partially parsed** (timestamps + numerics extracted; columns not fully labeled) |

### Metadata / Configuration Files (not yet parsed)

| Extension | Likely Role |
|-----------|-------------|
| `.par` | **Parameter definitions** — most likely maps internal signal IDs to engineering variable names, units, and scaling factors. This is the primary missing piece for full column labeling. |
| `.wcd` | Wind Component Data or channel descriptor — may define data channel layout for `.wfd` files |
| `.avr` / `.avm` | Averages — short-term and long-term statistical aggregates (mean, min, max per interval) |
| `.pea` | Possibly performance/alarm event archive |
| `.pgl` | Possibly power curve or performance guarantee log |
| `.sm` | Possibly status messages or state machine event log |
| `.wsr` | Possibly wind speed records or sensor summaries |
| `.wzd` | Wind Zone Data — possibly aggregated farm-level or sector-level statistics |

> **Critical gap:** The `.par` file is believed to contain the full signal dictionary. Without it, signal-to-engineering-variable mapping must be done manually.

---

## 3. Signal Naming Convention

Enercon uses a structured internal naming scheme for all telemetry fields. The prefixes encode the signal type:

| Prefix | Meaning |
|--------|---------|
| `mrw`  | Momentary/sampled measurement — wind turbine (e.g., `mrwSmpP` = sampled power) |
| `arw`  | Accumulated/cumulative counter — wind turbine (e.g., `arwAbW` = accumulated energy) |
| `mruc` | Momentary measurement — unit connection / substation |
| `aruc` | Accumulated counter — unit connection / substation |

### Currently Mapped Signals — WFD (turbine data)

| Internal Name | Mapped To | Unit |
|---------------|-----------|------|
| `mrwSmpP` | `power_kw` | kW |
| `mrwSmpVWi` | `wind_speed_ms` | m/s |
| `arwAbW` | `energy_ctr_kwh` | kWh (cumulative counter) |
| `mrwSmpQ` | `reactive_kvar` | kVAR |
| `mrwAbGoPos` | `nacelle_pos_deg` | degrees |
| `arwAbWorkH` | `work_hours` | hours (cumulative) |

### Currently Mapped Signals — UCD (substation data)

| Internal Name | Mapped To | Unit |
|---------------|-----------|------|
| `mrucSmpP` | `sub_power_kw` | kW |
| `mrucSmpQ` | `sub_reactive_kvar` | kVAR |
| `mrucSmpCos` | `sub_power_factor` | dimensionless |
| `mrucSmpFre` | `sub_freq_hz` | Hz |
| `mrucSmpV1/2/3` | `sub_volt1/2/3_v` | Volts |
| `arucAbWpr` | `sub_energy_produced_kwh` | kWh (cumulative) |
| `arucAbWcm` | `sub_energy_consumed_kwh` | kWh (cumulative) |

All remaining columns in the dBASE records are present in the parsed output but carry **unmapped Enercon-internal names**.

---

## 4. File Encoding and Binary Format

**Format:** dBASE III (standard binary container)  
**Encoding:** ASCII for field names and character values; fixed-width binary records

### dBASE III Header Layout (32 bytes)

| Offset | Size | Content |
|--------|------|---------|
| 0 | 1 byte | Version byte (0x03 = dBASE III) |
| 4 | 4 bytes (LE uint32) | Number of records |
| 8 | 2 bytes (LE uint16) | Header size in bytes |
| 10 | 2 bytes (LE uint16) | Record size in bytes |
| 32+ | 32 bytes each | Field descriptors (name, type, length, decimals) |
| `header_size` | — | Record data begins here |

### Field Descriptor (32 bytes each, starting at offset 32)

| Offset | Size | Content |
|--------|------|---------|
| 0 | 11 bytes | Field name (null-padded ASCII) |
| 11 | 1 byte | Field type: `N`=numeric, `D`=date, `C`=character |
| 16 | 1 byte | Field length in bytes |
| 17 | 1 byte | Decimal places |

### Record Layout

- Byte 0 of each record: deletion flag (`0x2A` = deleted, `0x20` = active)
- Bytes 1–N: field values as fixed-width ASCII strings packed sequentially

### Value Parsing Rules

| dBASE Type | Python Result |
|------------|---------------|
| `N` with decimals > 0 | `float` |
| `N` with decimals = 0 | `int` |
| `D` (YYYYMMDD) | `datetime.date` |
| `C` | `str` |
| Empty / null-padded | `None` |

> **Note on earlier `latin1` approach:** Before the dBASE III format was identified, files were opened with `latin1` encoding to preserve raw bytes without decoding errors. This is no longer needed — the parser now uses `rb` (binary) mode and `struct.unpack` directly.

---

## 5. Timestamp Reconstruction

Each record contains separate `Date`, `Hour`, `Minute`, and optionally `Second` fields. The parser combines them:

```python
row["_ts"] = datetime(d.year, d.month, d.day, int(h), int(m), int(s))
```

This yields a standard Python `datetime`, converted to `pandas.Timestamp` during loading. All data is at **15-minute resolution**.

---

## 6. Production Calculation Method

Active power production is **not stored directly as an interval value**. Instead, `arwAbW` is a **monotonically increasing cumulative energy counter** (kWh). Production per interval is derived by differencing:

```
production_kwh[t] = energy_ctr_kwh[t] - energy_ctr_kwh[t-1]
```

Safeguards applied:
- Negative deltas (counter reset or data gap) → set to `0`
- Deltas exceeding `20,000 kWh` per interval (≈ 4× the physical maximum for a 15-min window at 3 MW) → set to `NaN`

---

## 7. Directory Structure Expected

```
DATA_ROOT/
└── YYYY/
    └── MM/
        ├── YYYYMMDD.wfd    ← turbine telemetry (12 WTGs)
        ├── YYYYMMDD.ucd    ← substation data
        └── YYYYMMDD.wsd    ← met-mast / status data
```

File discovery uses recursive glob: `DATA_ROOT/**/*.wfd`

---

## 8. Current ML Pipeline State

| Stage | Status | Notes |
|-------|--------|-------|
| dBASE III parser | Complete | Reads header, fields, and records correctly |
| `.wfd` loader | Complete | 6 signals mapped; remaining columns loaded but unlabeled |
| `.ucd` loader | Complete | 9 signals mapped |
| `.wsd` loader | Partial | Timestamps and numeric values extracted; columns not labeled |
| Feature engineering | Partial | Only mapped columns usable as named features |
| XGBoost baseline | Complete | Trained on mapped `.wsd` columns |

### Baseline Model Results

| Metric | Value |
|--------|-------|
| MAE | 0.049 |
| RMSE | 0.057 |
| R² | 0.718 |

> The R² ceiling at 0.718 is likely caused by **unlabeled columns being excluded from training**. Key signals such as rotor RPM, pitch angle, generator temperatures, and operational state codes are present in the raw records but cannot be identified without the `.par` signal dictionary.

---

## 9. Open Questions Requiring Vendor Input

1. **`.par` file schema** — needed to map all remaining `mrw*`/`arw*` signal names to engineering variables with units
2. **Turbine model** — Enercon E-series model number would confirm rated power, rotor diameter, and expected signal set
3. **Alarm/event encoding** — if `.sm` or `.pea` files contain integer state codes, a lookup table is needed to decode operational states (e.g., curtailment, fault, maintenance)
4. **Counter rollover value** — the maximum value of `arwAbW` before it resets to zero (needed for robust delta calculation across long time series)

---

## 10. Dependencies

```
streamlit >= 1.35     # dashboard UI
pandas    >= 2.0      # data manipulation
plotly    >= 5.22     # interactive charts
# ML pipeline (separate, not in requirements.txt yet):
xgboost               # gradient boosting model
scikit-learn          # metrics and preprocessing
```

The parser (`parser.py`) and loader (`loader.py`) have **no third-party dependencies** — only Python standard library (`struct`, `os`, `glob`, `datetime`) and `pandas`.
