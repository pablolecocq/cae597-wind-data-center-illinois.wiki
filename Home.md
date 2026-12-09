# Wind resource analysis for a data center in Illinois

Code for the CAE 597 research project *Feasibility of Supplying an AI Data Center with Wind
Energy in Illinois*, Illinois Institute of Technology.

It downloads 25 years of hourly wind data for a region of Illinois, loads it into a database and
gives several ways of looking at it. Everything is standard library Python 3 except the
spreadsheet export, which needs `openpyxl`. No API key is needed: NASA POWER is open.

## The pipeline

    download_region.py  ->  build_db.py  ->  query.py
    CSV from NASA POWER     SQLite            make_excel.py
                                              make_dashboard.py

Three steps, in order:

1. **[Downloading the data](Downloading-the-data)**. 48 cells of the MERRA-2 grid, 18 variables,
   hourly, 2001 to 2025. 1200 requests and about 1.1 GB of raw CSV.
2. **[Building the database](Building-the-database)**. The CSV files go into a single SQLite
   file of about 3.7 GB, with three tables and three views.
3. **[Querying and exporting](Querying-and-exporting)**. A read only console, a spreadsheet
   export and an offline dashboard.

## Where to start

| If you want to | Go to |
|---|---|
| Understand what the data is and why the unit is a grid cell | [Downloading the data](Downloading-the-data) |
| See the schema and why it is built that way | [Building the database](Building-the-database) |
| Run a query | [Querying and exporting](Querying-and-exporting) |
| Check that the data is sound | [Verification](Verification) |
| Rebuild everything from nothing | [Reproducing the data](Reproducing-the-data) |
| Know what each file does | [Scripts](Scripts) |

## State of the work

What is written is the part that gets the data in and makes it available. The resource analysis
itself, meaning the quality control, the statistics by season and hour, the vertical
extrapolation, the Weibull fit and the energy yield, is **not written yet**. That is the next
piece of work.

## Source of the data

NASA POWER hourly product, derived from MERRA-2. The hourly product begins on 1 January 2001,
which is what sets the 25 year record. <https://power.larc.nasa.gov/>
