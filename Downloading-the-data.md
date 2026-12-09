# Downloading the data

```
python download_region.py
```

Downloads 48 cells of the MERRA-2 grid, 18 variables, at hourly resolution, from 2001 to 2025.
That is 1200 requests and about 1.1 GB of raw CSV in `data/region/raw/`.

The run takes roughly 55 minutes. It is idempotent: a year already on disk is skipped, so the
script can be interrupted and started again.

## Why the unit is a cell and not a point

NASA POWER takes a latitude and a longitude, but it does not return the value at that point. It
returns the average over the cell of the MERRA-2 grid that contains it, about 55 by 53 km. The
cell centres sit at

    latitude   -90 + 0.5 i
    longitude  -180 + 0.625 j

so any two coordinates inside the same cell give back exactly the same series. Working in cells
rather than in points keeps that explicit instead of creating an illusion of resolution the data
does not have.

The box covers 6 rows by 8 columns, reaching from the Wisconsin border down past Springfield and
from Davenport across to Indianapolis.

## Why one request per year

The POWER API rejects a CSV request longer than about one year with a 422. So the download loops
over cell and year, which is where the 48 x 25 = 1200 requests come from. Each response is
cached to disk under `data/region/raw/` before anything is parsed.

## The 18 variables

| Group | Variables |
|---|---|
| Wind speed and direction | `WS10M`, `WD10M`, `WS50M`, `WD50M` |
| Wind components | `U10M`, `V10M`, `U50M`, `V50M` |
| Temperature | `T2M`, `T10M`, `TS`, `T2MDEW` |
| Pressure and humidity | `PS`, `QV2M`, `RH2M` |
| Precipitation | `PRECTOTCORR`, `PRECSNO` |
| Boundary layer | `PBLTOP` |

Two of them are worth a word. The **components** `U` and `V` are redundant with speed and
direction, but they are downloaded anyway because they give a free integrity check: `WS50M` has
to equal `sqrt(U50M^2 + V50M^2)`. See [Verification](Verification).

`WS2M` and `WD2M` are deliberately **left out**. Wind at 2 m over Illinois is wind inside the
crop: maize in this part of the state reaches 2.5 to 3 m, so the 2 m level is below the canopy
for much of the year and is not usable for a vertical profile.

## Units and fill values

- `PS` comes in **kPa**, not Pa.
- `T2M` and the other temperatures come in **degrees Celsius**, not kelvin. The ideal gas law
  needs kelvin, so the conversion happens in the analysis and not in the download.
- Where POWER has nothing to give it writes **-999**. That value is loaded as `NULL` and never
  as a number. See [Building the database](Building-the-database).

## Single point download

`download_power.py` does the same thing for one point instead of a region. It was written first
and is kept because it prints a quality control report for a single site, which is quicker to
read than a query against the full database.
