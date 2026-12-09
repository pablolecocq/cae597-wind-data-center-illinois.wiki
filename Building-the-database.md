# Building the database

```
python build_db.py              # load whatever is missing
python build_db.py --rebuild    # delete the database and rebuild it from the CSV
python build_db.py --summary    # recompute cell_summary only
python build_db.py --check      # integrity report
```

Produces `data/region/power.db`, about 3.7 GB, in roughly 8 minutes from nothing.

## Why a database and not files

The record is 10.5 million rows. It does not fit in a spreadsheet, and leaving it as 1200 CSV
files means writing a new script for every question. In a single SQLite file a question like the
mean wind speed in January for every cell is one query. SQLite needs no server and the whole
thing is one file that can be copied.

## Schema

### `cells`, 48 rows

| Column | Meaning |
|---|---|
| `cell_id` | Primary key, built from the centre coordinates |
| `lat`, `lon` | Centre of the cell |
| `lat_min`, `lat_max`, `lon_min`, `lon_max` | Edges |
| `elevation` | Metres above sea level |
| `water_frac`, `is_water` | Estimated fraction of the cell that is Lake Michigan |
| `state` | Approximate, from the position of the centre |
| `eligible`, `reason` | Whether the cell competes as a candidate region, and why not |

### `hourly`, 10,518,912 rows

`WITHOUT ROWID`, primary key `(cell_id, ts_utc)`, plus indices on `(cell_id, year)`,
`(cell_id, month)` and `(cell_id, hour)`.

| Columns | Meaning |
|---|---|
| `cell_id` | Which cell |
| `ts_utc`, `ts_local` | Both time stamps |
| `year`, `month`, `day`, `hour` | Taken from the **local** stamp, stored as fields |
| 18 variable columns | Lower case names of the POWER parameters |

### `cell_summary`, 48 rows

Mean speeds at 10, 50 and 100 m, the shear exponent, mean air density, power density at 50 and
100 m, seasonality and the record count. Recomputed on its own with `--summary`.

### Views

| View | Groups by |
|---|---|
| `v_annual` | cell and year: mean and maximum speed |
| `v_monthly` | cell and month |
| `v_diurnal` | cell and hour of the day |

## Four design decisions

These are the ones that would be painful to change later.

**1. Both time stamps are stored.** Local time is UTC minus 6 hours, central standard time with
no daylight saving. The grouping fields come from the local stamp and are stored as columns, so
grouping by season or by hour of the day is a plain `GROUP BY` and the six hour shift cannot be
forgotten halfway through an analysis. Standard time and not clock time, because clock time
repeats one hour and skips another every year, which breaks the one record per hour guarantee.

**2. The fill value is a `NULL`.** POWER writes -999 where it has nothing. Loaded as a number it
would silently drag down every average it touched. Loaded as `NULL`, SQL aggregate functions
skip it on their own.

**3. The key is the pair cell and time stamp.** A duplicate record is impossible to insert, even
if a download is repeated or interrupted halfway.

**4. The raw CSV files are the source of truth and are never modified.** If the database turns
out to be wrong it is rebuilt from them in minutes, without asking NASA for anything again. This
is also what makes the numbers of the final report traceable: every one of them comes from a file
that arrived from NASA and a script that can be read.

## Two labels that needed care

Both of these were wrong on the first attempt and are worth knowing about before trusting the
`state` and `is_water` columns.

**The Illinois and Iowa border is not a meridian.** It is the Mississippi, which leans from
about -90.2 at the latitude of Dubuque to about -91.4 at Quincy. Modelled as a fixed meridian, it
labelled cells that are plainly in Illinois as Iowa. It is now a straight line fitted to those
two points.

**Elevation alone does not detect water.** The obvious test, low elevation means lake, fails
because the Illinois River valley drops to 172.7 m, which is *below* the 176 m surface of Lake
Michigan. The column is now a water fraction interpolated between the lake level and a reference
land elevation of 210 m, gated to the northeast corner where the lake actually is.

Both columns are approximations over a 55 km cell, so many cells straddle more than one state.
They are meant for filtering, not for quoting.

## Performance notes

The load runs one transaction per cell-year with `journal_mode=OFF` and `synchronous=OFF`, which
is safe here because a failed load is recovered by rebuilding and not by rolling back.

`WITHOUT ROWID` stores the rows in primary key order, which makes a lookup by cell immediate but
means there is no shortcut for counting. See the speed note in
[Querying and exporting](Querying-and-exporting).
