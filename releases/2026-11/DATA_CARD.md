# Munich air and weather conditions, 2026-11

Exported 2026-12-03 08:08 UTC from the munich-air-quality-monitor database.

## Files

- `hourly_conditions.csv`: 674 hours of model air quality and weather for Munich, with condition labels (rain, strong_wind, low_visibility, haze_risk, clear) and a visibility risk.
- `stations.csv`: 1440 station-hours measured at München/Lothstraße (720), München/Landshuter Allee (720).

## Coverage

674 of 720 hours in the month (94%). The project started collecting on 17 Oct 2026, so earlier months are partial.

## Condition labels

- clear: 569 hours
- rain: 41 hours
- low_visibility: 35 hours
- haze_risk: 33 hours

## Sources

- Model air quality and weather: [Open-Meteo](https://open-meteo.com/) (CAMS European air-quality model), CC BY 4.0. Values describe the city area, not one street.
- Measured air quality: Umweltbundesamt, with data from Bavaria's air monitoring network (stations DEBY039 and DEBY115). Recent values are provisional until validated.

## Known limits

- `time` is Munich clock time. In the hour the clocks go back, two hours share one label; `stations.csv` also has `time_utc`, which is unambiguous.
- Station values are hourly averages; model values are for the hour as given by Open-Meteo.
- The condition thresholds are working definitions (see `src/config.py`), not official ones.
