# Weather-Related Power Outages in Paraná (2020–2025)

Data science project (Integrative Project, Specialization in Data Science, UTFPR) that investigates how
severe weather relates to unscheduled power outages in the Brazilian state of Paraná, using electricity
interruption records from ANEEL and hourly observations from INMET weather stations.

**Author:** Luiza Sabchuk · **Advisor:** [advisor name] · **Year:** 2026

> The project studies **associations** between weather and outages. An interruption record alone does not
> establish that a weather event caused it, and the results below should not be read as causal effects.

## Main findings

On **severe-weather days** (rain or wind above the 95th percentile of the study period), unscheduled outages are
substantially more frequent than on normal days **of the same month**, and the increase follows the expected order
of cause classes:

| Cause class (as reported by the distributors) | Rate ratio (95% CI) | Estimated excess records on severe days |
|---|---|---|
| Explicit weather (wind, atmospheric discharge, flooding) | 4.6 (4.0–5.4) | ~146,000 (28.5% of the class) |
| Potentially weather (trees or vegetation, erosion) | 2.7 (2.4–3.0) | ~51,000 (14.3%) |
| **Unclassified (cause not identified)** | **1.9 (1.8–2.1)** | **~63,000 (8.7%)** |
| Other (corrosion, animals, equipment, third parties, …) | 1.3 (1.3–1.4) | ~49,000 (3.0%) |

- Outages with no declared cause are about 1.9 times more frequent on severe days, which is consistent with part of them
  having a weather origin that the cause labels do not state.
- The effect grows with the severity threshold (for unclassified outages: 1.78 at the 90th percentile, 1.94 at the 95th,
  2.32 at the 99th) and is stable to the minimum number of stations required per day.
- Wind is more strongly associated with outages than rain, in every cause class.
- Severe days are followed by larger outages: the rate ratio for affected consumer units is higher than for the number
  of records (7.0 versus 4.6 for explicit weather causes). This measure is provisional (see *Limitations*).
- About 80% of the severe days fall between September and March, which matches the known storm season in Paraná.

The excess is a **lower bound** on the weather contribution, because weather also causes outages on days below the threshold.

| | |
|---|---|
| ![Monthly medians](reports/figures/fig1_monthly_medians.png) | ![Rate ratios](reports/figures/fig4_rate_ratios.png) |

## Data

| Source | Content | Access |
|---|---|---|
| **ANEEL** (National Electric Energy Agency) | Interruption records of electricity distributors, 2020–2025 (annual Parquet files) | [ANEEL open data portal](https://dadosabertos.aneel.gov.br/) |
| **INMET** (National Institute of Meteorology) | Hourly data from automatic weather stations, annual ZIP files | [INMET historical data](https://portal.inmet.gov.br/dadoshistoricos) |

The raw data are **not** included in this repository. See [`data/README.md`](data/README.md) for the expected file names and folders.

Distributors analyzed: COPEL-DIS, COCEL and PACTO ENERGIA PR. They operate exclusively in Paraná, which allows the
state-level analysis without a municipality field. After removing 243 exact duplicates the dataset has 3,804,323
records, of which 3,490,729 (91.8%) are unscheduled interruptions. The weather data cover 26 automatic stations in Paraná
(1,350,288 hourly observations).

## Method

1. **ANEEL preparation** (`01`): load and filter the three distributors, validate dates and years, standardize cause labels,
   remove exact duplicates, and classify causes with an explicit label-to-class table
   ([`docs/cause_classification.csv`](docs/cause_classification.csv)).
2. **Weather preparation** (`02`): read the Paraná stations from the INMET ZIP files, convert UTC to local time (UTC−3),
   flag suspect gusts, and build station-day and state-day indicators together with the number of stations reporting.
3. **Daily series and join** (`03`): count unscheduled outages per day and cause class, and join them with the daily weather indicators.
4. **Analysis** (`04`): define severe days, fit Poisson regressions with month, year and weekday fixed effects and a coverage
   control (Newey-West standard errors, 7 lags), estimate the excess of outages, and run robustness checks.

Cause classes: `explicit_weather` (the label names a meteorological phenomenon), `potential_weather` (weather may be involved
but is not established), `unclassified` (cause not identified or label malformed) and `other` (no indication of weather).
Scheduled interruptions are excluded from the analysis because they cannot be caused by weather.

## Repository structure

```
├── README.md
├── requirements.txt
├── data/
│   ├── README.md           # how to obtain and where to place the data
│   ├── raw/                # ANEEL and INMET files (not versioned)
│   └── processed/          # generated tables (not versioned)
├── docs/
│   ├── cause_classification.csv   # label-to-class table used in the analysis
│   └── data_notes.md              # data caveats and assumptions
├── notebooks/              # run in numeric order
└── reports/
    ├── figures/
    └── tables/
```

## How to reproduce

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows (on macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```

Place the data as described in [`data/README.md`](data/README.md) and run the notebooks in `notebooks/` in order:
`01_aneel_preparation`, `02_meteorological_preparation`, `03_daily_series_and_join`, `04_analysis`.
Each notebook reads the files saved by the previous ones in `data/processed/`. Tested with Python 3.10, pandas 2.3.3,
NumPy 2.2.6, SciPy 1.15.3 and statsmodels 0.15.0.

## Limitations

- **Spatial coverage.** Weather comes from 26 stations, and the number reporting each day varies (median 10 to 21 by year).
  Events smaller than the station spacing can be missed.
- **Missing weather data.** About a third of the rain and gust values are blank, mostly during long station outages, which may be
  more likely during storms.
- **Suspect values.** Gusts at one station on 20–21 December 2025 were excluded: no outage spike and no support from other stations.
- **State-level analysis.** The 2020–2025 ANEEL records have no municipality field (confirmed by ANEEL, personal communication, [date]),
  so outages and weather are aggregated for the whole state.
- **Distributor coverage.** COPEL-DIS holds about 99% of the records. Permissionaires and cooperatives are not in the ANEEL dataset.
- **Cause labels.** About 22% of unscheduled records have no identified cause. Some labels, such as emergency maintenance shutdowns,
  may follow weather events.
- **Data dictionary.** The ANEEL data dictionary for 2020–2025 was not available during the project. The meaning of the consumer
  columns was inferred from the data and is documented in [`docs/data_notes.md`](docs/data_notes.md).
- **Association, not causation.**

## Future work

Denser networks and lightning detection data (for example from SIMEPAR, whose access requires a formal request), a municipality-level
analysis when ANEEL data with the municipality field become available for earlier years, and event-based case studies
such as the storm of 22 September 2025.

## Acknowledgments and data use

Data are the property of ANEEL and INMET and are subject to their terms of use. Only code, documentation and derived result tables
are shared here.

<!-- Add here, if required by your institution, a statement about the use of AI assistance. -->
