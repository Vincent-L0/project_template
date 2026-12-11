# Project data

All eight files used by `notebook.ipynb` are below.

| File | Provider | Source |
|---|---|---|
| 1990-2026 Average Monthly Temperature.csv, 1990-2026 Average Monthly Precipitation.csv, 1990-2026 Monthly CDD.csv, 1990-2026 Monthly HDD.csv | NOAA NCEI, Climate at a Glance (Virginia, statewide, monthly) | https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/statewide/time-series |
| HS861M 1990-2009(Monthly).csv, HS861M 2010-(Monthly-States).csv | U.S. EIA, Form 861M (residential sales, price, customers) | https://www.eia.gov/electricity/data/eia861m/ |
| PRISM_tdmean_..._37.5385_-77.4346.csv | PRISM Climate Group, 4 km monthly mean dew point near Richmond, VA | https://prism.oregonstate.edu/ |
| CPIAUCSL.csv | U.S. BLS via FRED (CPI-U, all items) | https://fred.stlouisfed.org/series/CPIAUCSL |

**Accessed:** October–November 2026, downloaded as CSV from each site.

**Recreating the analytic data:** Run `notebook.ipynb` from the top. It filters the EIA files to Virginia, converts all dates to YYYYMM, trims to Jan 1990–Aug 2026, fills the one missing CPI month (Oct 2025) by linear interpolation, merges everything into 440 monthly rows, and computes the inflation-adjusted total bill.
