# Scripts

About 1700 non-empty lines of Python, standard library only except for the spreadsheet export.

| File | Lines | Purpose |
|---|---|---|
| `download_region.py` | 203 | The 1200 requests to NASA POWER for the 48 cells |
| `build_db.py` | 406 | Loads the CSV files into SQLite and computes the summary of each cell |
| `query.py` | 134 | Read only query console, with CSV export |
| `make_excel.py` | 383 | Spreadsheet export, for looking at a cell by hand |
| `make_dashboard.py` | 356 | A single HTML file with the summary, which opens with no internet |
| `map_region.py` | 241 | Map of the 48 cells over the region |
| `download_power.py` | 273 | Single point download, written before the regional one |
| `transmission_lines_hifld.geojson` | | Transmission lines of the area, from the HIFLD open layer |

## What is not here yet

The resource analysis. That means the quality control, the statistics by year, month, season and
hour of the day, the day and night split from solar geometry, the circular statistics for
direction and the wind rose, the vertical extrapolation to hub height, the Weibull fit, the air
density correction, the power density and the energy yield.

The equations for all of it are written up in the project report. The code is the next piece of
work, and it will go in this repository as it is written.

## Conventions

- Comments and docstrings are in Spanish, since this is a student project. The wiki is in
  English.
- No script writes to `data/region/raw/`. Those files arrive from NASA and stay as they are.
- Paths are resolved relative to the script's own location, not to the working directory, so
  everything can be run from anywhere.
- Nothing depends on anything outside the standard library except `make_excel.py`.
