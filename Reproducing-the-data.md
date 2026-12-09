# Reproducing the data

The data is **not in the repository**. The database is 3.7 GB and the raw CSV files another
1.1 GB, so neither belongs in git. `data/` is in the `.gitignore`.

Everything is regenerated from the two scripts:

```
python download_region.py    # about 55 minutes, 1200 requests, 1.1 GB
python build_db.py           # about 8 minutes, 3.7 GB
```

Both steps are idempotent. A year already on disk is not downloaded again and a cell already
loaded is not loaded again, so either one can be interrupted and started over.

Nothing else is needed. There is no API key, no account and no configuration file: NASA POWER is
open and the box and the parameter list are constants at the top of `download_region.py`.

## Requirements

Python 3 and nothing else, except `openpyxl` if the spreadsheet export is wanted:

```
pip install openpyxl
```

Disk space: about 5 GB for the two together.

## Changing the region

The download box is set by four constants at the top of `download_region.py`: the latitude and
longitude limits and the grid steps `DLAT` and `DLON`, which are 0.5 and 0.625 because those are
the MERRA-2 cell sizes and should not be changed.

To study a different area, move the limits and run the two scripts again. The rest of the code
reads the cell list out of the database and does not assume anything about where the cells are,
so no other file needs editing.

That is the reason for downloading a whole region in the first place rather than a single point.
The analysis is written once and then run over whatever cells are chosen, and the only cost of
covering more ground is disk space.

## Layout on disk

    code/
      data/
        region/
          raw/            1200 CSV files, one per cell and year
          cells.json      the cell list with coordinates and labels
          power.db        the SQLite database
          download.log    what was requested and when
