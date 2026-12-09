# Querying and exporting

## The query console

```
python query.py --tables                           # schema and table sizes
python query.py --rank                             # eligible cells by power density
python query.py "SELECT * FROM cell_summary LIMIT 5"
python query.py "SELECT ..." --csv out.csv         # export instead of print
python query.py "SELECT ..." --all                 # no row limit
python query.py -f myquery.sql
```

The database is opened **read only**, through a `file:...?mode=ro` URI, so a mistaken query
cannot damage it. By default at most 50 rows are printed. Reals are formatted to three decimals
and integers with thousands separators.

The script resolves the path to the database relative to its own location, so it can be called
from anywhere without changing directory first.

## A note on speed

This matters if the console seems to hang.

Anything with `WHERE cell_id = ...` goes through an index and comes back immediately. A query
that has to touch every row has to read the whole 3.7 GB from disk and takes minutes.

`--tables` is one of the slow ones, because it counts the rows of `hourly`, and a `WITHOUT
ROWID` table has no shortcut for that. If all that is wanted is the record count per cell, this
is instant instead, because it reads the 48 row summary table:

```sql
SELECT cell_id, n, years FROM cell_summary;
```

## Example queries

Wind speed and direction at 10 m for one hour, across every cell:

```sql
SELECT cell_id, ws10m, wd10m
FROM hourly
WHERE ts_local = '2010-04-03 12:00'
ORDER BY ws10m DESC;
```

The diurnal cycle of one cell:

```sql
SELECT hour, ROUND(ws10, 3) AS ws10, ROUND(ws50, 3) AS ws50
FROM v_diurnal
WHERE cell_id = 'c_p040.00_m088.125'
ORDER BY hour;
```

Interannual variability of one cell:

```sql
SELECT year, n, ROUND(ws50, 3) AS ws50, ROUND(max_ws50, 2) AS peak
FROM v_annual
WHERE cell_id = 'c_p040.00_m088.125'
ORDER BY year;
```

## Spreadsheet export

```
python make_excel.py
```

Needs `openpyxl`. Writes a workbook with one sheet of raw hourly data and summary sheets for
annual, monthly, diurnal and directional statistics. The summary sheets are built from
**spreadsheet formulas over named ranges**, not from values computed in Python, so the
aggregation can be checked by hand against the raw sheet.

That turned out to be worth doing. The first version lost exactly one record, because
`openpyxl`'s `ws.cell()` creates the cell it is asked about and so moves `max_row`, which left
every named range one row short. It was caught by comparing the sheet totals against the same
figures computed with numpy. Numbers that are computed two independent ways are the only ones
worth trusting.

## Offline dashboard

```
python make_dashboard.py
```

Writes a single self-contained HTML file. Every chart is inline SVG and there is no reference to
any CDN, so it opens with no internet connection, which is the point: it is meant to be shown on
a laptop in an office.

## Map of the cells

```
python map_region.py
```

Writes an HTML map of the 48 cells over the region, with a satellite layer, so that the download
box can be checked against actual geography rather than against coordinates.
