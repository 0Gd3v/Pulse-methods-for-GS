# Pulse methods for gas sensors

This repository is a research and experimental-data archive for investigating thermal-pulse measurements of metal-oxide-semiconductor (MOS) gas sensors. The goal is to study whether short, controlled changes to a sensor's heater temperature can provide additional information about gas exposure, potentially reducing the time, energy, or material needed to collect useful measurements. These are research aims, not established performance claims.

## Thermal-pulse method

Many MOS gas sensors use a heated, metal-oxide sensing layer. In a conventional measurement, the heater is held at a fixed operating temperature and the sensor's electrical response—often resistance or conductance—is recorded while the sensor is exposed to a target gas and then allowed to recover.

In a thermal-pulse experiment, the heater temperature is deliberately varied over time according to a repeatable profile, such as a sequence of temperature setpoints or heating and cooling phases. The sensor response is recorded alongside the heater command and, where available, the measured heater temperature. The response across the profile can reveal temperature-dependent changes in adsorption, reaction, and desorption that a single steady-temperature reading may not capture. Pulse duration, temperature range, timing, and recovery conditions are experimental parameters; they must be selected for the particular sensor and validated safely.

A typical study compares pulse measurements with a steady-temperature baseline under controlled gas conditions. Record the sensor and heater details, gas composition and concentration, flow and humidity, ambient conditions, timing, calibration, and acquisition settings. Include blank or carrier-gas runs, repeat measurements, and recovery periods where appropriate. Preserve the unmodified measurements and document all processing so that results can be reproduced and interpreted.

The method does not, by itself, guarantee better selectivity, sensitivity, lower power, faster detection, or fewer required samples. Those outcomes depend on the sensor, pulse profile, test conditions, and analysis, and should be demonstrated against an appropriate baseline. Do not treat commanded heater temperature as measured temperature unless it has been independently verified.

## Repository layout

```text
docs/                    Method notes, protocols, and research documentation
experiments/              Experiment records organized by experiment ID
data/
  raw/                    Original, unmodified instrument exports
  processed/              Derived or cleaned data, linked to source records
  metadata/               Machine-readable sample and run metadata
analysis/                 Notebooks and analysis code
scripts/                  Reusable acquisition and data-processing utilities
results/                  Generated figures, tables, and reports
references/               Bibliographic records and literature notes
archive/                  Read-only records of completed study snapshots
```

Each folder contains a short README with its purpose and handling guidance. Use a unique, stable experiment ID (for example, `YYYY-MM-DD_sensor-shortname_run-001`) to connect the experiment record, metadata, raw files, analysis, and outputs. Keep raw data unchanged; save transformations separately and record their source files, processing steps, and software versions. Do not commit sensitive information or large instrument exports without first checking repository policy; use an approved external archive when necessary and retain a stable reference and checksum here.

## Getting started

1. Read the guidance in `docs/` and `experiments/`.
2. Create an experiment record before collecting data, including the protocol and instrument configuration.
3. Store original exports under `data/raw/` and the corresponding metadata under `data/metadata/`.
4. Put reproducible processing and analysis in `scripts/` or `analysis/`; save derived data and outputs separately.
5. Before archiving a completed study, verify the links between records and data, document limitations, and preserve a read-only snapshot or its approved external archive reference.

No experimental data or validated protocol is included yet. Add study-specific procedures and results only after they have been reviewed and recorded.
