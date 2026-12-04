# Data notes and assumptions

## ANEEL interruption records (2020–2025)

- **No municipality field.** ANEEL confirmed by e-mail (personal communication) that, until 2025, the interruption data did not
  include the municipality of the interrupted element. The field exists only from 2026 on. The analysis is therefore at the state level.
- **Data dictionary.** The dictionary published on the ANEEL website describes the current structure (from January 2026). ANEEL stated that the
  version for data up to December 2025 would be added. The meaning of some columns was inferred from the data.
- **Consumer columns (inferred).** `NumConsumidorConjunto` behaves like the total number of consumers of the consumer set
  (1,582 to 108,862), and `NumUnidadeConsumidora` like the number of affected consumer units: it never exceeds the total of the set and is
  never zero. Measures based on it are treated as provisional.
- **Time zone.** Interruption timestamps are assumed to be local time. This is supported by the start-hour profile: weather-related
  interruptions peak in the afternoon (16h–17h) and maintenance-related ones in working hours.
- **Distributor identifiers** have trailing whitespace in the source files and are stripped before filtering.
- **Duplicates.** 243 rows identical across all selected columns (0.006%) were removed.
- **Interruption duration.** About a quarter of all records last 3 minutes or less (minimum 0); among unscheduled records the first quartile is 10 minutes and the median 106 minutes. No duration filter was applied.
- **Scope.** Only unscheduled interruptions are used in the analysis.

## INMET station data

- **Format.** Semicolon-separated, decimal comma, 8 metadata lines followed by the table, blank cells for missing values, UTC timestamps
  (`0000 UTC`). Columns are located by name, and the date format is detected per file.
- **Time zone.** Hours are converted to local time (UTC−3, fixed, since Brazil had no daylight saving time in 2020–2025) before grouping by day.
  The first three hours of 2020 therefore fall on 31 December 2019, and 31 December 2025 has 21 hours. Days outside the period are dropped.
- **Stations.** 26 stations in 2020, 2021 and 2023–2025, and 24 in 2022 (Castro and Nova Tebas are absent). Four stations changed coordinates during
  the period (Castro about 4.8 km, Goioerê 3.4 km, Nova Tebas 1.0 km, Laranjeiras do Sul 0.9 km), which is irrelevant for the state-level analysis.
- **Missing values.** About a third of rain and gust values are blank, mostly in long station outages. Missing values are never treated as zero.
  A station-day is valid only with at least 18 valid hourly values.
- **Suspect gusts.** Gusts of at least 30 m/s with no mean wind speed to corroborate them are flagged, and the gusts of one station on
  20–21 December 2025 are excluded manually (no outage spike that day and no support from other stations). Raw values are kept in the
  hourly table; `GustQC` is the cleaned column.
- **Coverage.** Every daily indicator is paired with the number of stations that contributed. Days with fewer than 10 stations are excluded from the
  main analysis because the maximum over fewer stations is systematically lower.
