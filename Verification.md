# Verification

Three checks were run on the loaded data. All three pass.

## 1. No missing values

There is no `NULL` in any of the wind variables, in any of the 48 cells, over the whole 25 year
record. POWER writes -999 where it has nothing, and over this region and period it never did.

That is expected rather than lucky. MERRA-2 is a reanalysis, which means a model constrained by
observations and not an instrument. There is no sensor that can fail and no hole in the time
axis. It is checked anyway, because the alternative is assuming it.

## 2. Speed agrees with the components

`WS50M` has to equal `sqrt(U50M^2 + V50M^2)`, since they describe the same vector. Recomputing
the speed from the components and comparing against the delivered speed gives a maximum
deviation of **0.005 m/s**, which is the rounding of the CSV files.

This is the strongest of the three checks, because it is the only one that could catch a
corrupted or misaligned download. Two columns that were written independently by the API have to
agree through an identity, and they do, row by row, across 10.5 million rows.

## 3. The record is complete

Every cell holds exactly **219,144** hourly records, with no gap and no duplicate. That is the
complete 25 years from 2001 to 2025 counted in UTC:

    25 years x 8760 h  +  6 leap days x 24 h  =  219,144

Times 48 cells, that is the 10,518,912 rows of the `hourly` table.

## What the completeness check turned up

Counting by **local** year rather than by UTC year gives something more interesting. Local time
is UTC minus 6 hours, so the first record, 2001-01-01 00:00 UTC, becomes 2000-12-31 18:00 local.
Six hours fall into the year 2000, and the last local day ends six hours early.

| Local year | Records | Recovery rate |
|---|---|---|
| 2000 | 6 | 0.001 |
| 2001 to 2024 | 8760, or 8784 in a leap year | 1.000 |
| 2025 | 8754 | 0.999 |

The analysis requires a recovery rate of at least 0.95 for a year to enter the long term
statistics. Applied here, that rule drops the year 2000 and keeps 2025, which selects the 25
usable years on its own with nothing decided by hand. A quality control rule that does real work
on the very first dataset it meets is a rule worth keeping.

## How to repeat the checks

```
python build_db.py --check
```

Reports the row counts, the per year completeness and the comparison against the components.
Note that it reads the whole table, so it takes a few minutes.
