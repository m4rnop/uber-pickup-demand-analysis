# Uber pickup demand in the New York City area

When did Uber record the most pickups, and how concentrated were they in Manhattan? Across **4,534,327 pickup records from April through September 2014**, the busiest hour was **5–6 pm**. Manhattan accounted for **78.05% of pickups within NYC**.

[Analysis notebook](notebooks/uber_complete_analysis.ipynb) · [Research report](reports/final_report.pdf) · [Offline map](outputs/interactive_map/index.html)

## Key findings

| Question | Result |
|---|---|
| How did volume change? | [Monthly pickups](outputs/tables/monthly_counts.csv) rose each month, from 564,516 in April to 1,028,136 in September. Both months had 30 days. |
| How large was the hourly range? | Across all dates, [336,190 pickups](outputs/tables/hourly_counts.csv) occurred from 17:00 to 17:59, compared with 45,865 from 02:00 to 02:59. |
| Where were pickups recorded? | [4,411,894 fell inside NYC](outputs/tables/borough_summary.csv) (97.30% of all records). Manhattan contributed 3,443,457, or 75.94% of the full dataset. |
| What lay outside the city? | Of [122,433 outside pickups](outputs/geographic/outside_nyc_state_counts.csv), 92,649 matched New Jersey. One matched Massachusetts and 49 had no state match. |

![Pickup totals by weekday and local hour](outputs/figures/day_hour_heatmap.png)

The heatmap pools dates across six months. To compare months of different lengths, the next chart uses pickups per calendar day.

![Average daily pickups from April through September](outputs/figures/monthly_demand.png)

## Data and methods

The six CSVs from [FiveThirtyEight’s TLC release](https://github.com/fivethirtyeight/uber-tlc-foil-response/tree/master/uber-trip-data) contain timestamps, coordinates and dispatch base codes. [Source notes](data/README.md) cover the included NYC Open Data and Census boundaries and how to restore missing CSVs.

- **Validation.** pandas checks row counts, timestamps, source months, coordinates and base codes. [Repeated rows](outputs/tables/monthly_data_quality.csv) remain in the analysis because there is no unique trip ID.
- **Geography.** GeoPandas and Shapely test each point against the combined borough boundary before assigning boroughs. The 2026 borough snapshot postdates the pickups. The 2014 Census polygons leave [64 records unmatched](outputs/geographic/geographic_reconciliation.csv), including 15 inside NYC. All remain in the totals.
- **Comparisons.** The analysis compares hourly profiles across weekdays, months, boroughs and bases. [Five chi-square tests](outputs/tables/statistical_tests.csv) include effect sizes. Spatial and temporal clustering limit the interpretation of p-values.

These records describe observed pickups in a regional sample. They cannot establish nationwide coverage, unmet demand, vehicle routes, destinations or driver supply.

## Run locally

From the repository root with Python 3.11 or newer (tested here with 3.15), run the following commands on macOS or Linux.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python src/analysis.py
```

On Windows use `py -m venv .venv` and activate with `.venv\Scripts\Activate.ps1`. The analysis rebuilds the classified Parquet file, tables and figures. Alternatively, run `jupyter lab` and execute the main notebook in order. Its first code cell runs the same pipeline. The [duplicate check](notebooks/01_data_understanding_and_spatial_analysis.ipynb) is an independent exploration.

## Repository guide

| Location | Contents |
|---|---|
| [data](data/) | Six pickup files and two boundary datasets |
| [src](src/) and [notebooks](notebooks/) | Python analysis, export scripts and Jupyter workflows |
| [outputs](outputs/) | Processed records, tables, geographic checks, Matplotlib and seaborn figures, [presentation graphics](outputs/presentation_visuals/README.md) and map |
| [reports](reports/) | Research report and [validation notes](reports/final_validation_summary.md) |

To explore the map, download the HTML file and open it locally in a modern browser. To rebuild optional exports after analysis, run `python src/build_interactive_map.py`, `python src/presentation_visuals.py` or `python src/build_report.py`.
