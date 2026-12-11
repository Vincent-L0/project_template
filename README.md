# DS 3001 Semester Project

Fork this repository once for your team and use the fork as the single record of your semester project.

## Project information

- **Project title:** Impact of Weather Characteristics on Household Energy Prices
- **Team members:** Ashley Hughes, Tiffany Kim, Vincent Lam
- **Repository URL:** https://github.com/Vincent-L0/project_template

## Repository structure

```text
.
├── README.md
├── notebook.ipynb
├── final_report.docx
└── data/
    └── README.md
```

- `notebook.ipynb` is the primary notebook. It runs from beginning to end
  and reproduce the results reported in `final_report.docx`.
- `final_report.docx` is the required report template. Complete it without
  changing the filename.
- `data/` contains the data needed to reproduce the analysis or instructions
  for obtaining data that cannot be included in the repository.

# Project data

All eight files used by `notebook.ipynb` are in this folder.

| File | Provider | Source |
|---|---|---|
| 1990-2026 Average Monthly Temperature.csv, 1990-2026 Average Monthly Precipitation.csv, 1990-2026 Monthly CDD.csv, 1990-2026 Monthly HDD.csv | NOAA NCEI, Climate at a Glance (Virginia, statewide, monthly) | https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/statewide/time-series |
| HS861M 1990-2009(Monthly).csv, HS861M 2010-(Monthly-States).csv | U.S. EIA, Form 861M (residential sales, price, customers) | https://www.eia.gov/electricity/data/eia861m/ |
| PRISM_tdmean_..._37.5385_-77.4346.csv | PRISM Climate Group, 4 km monthly mean dew point near Richmond, VA | https://prism.oregonstate.edu/ |
| CPIAUCSL.csv | U.S. BLS via FRED (CPI-U, all items) | https://fred.stlouisfed.org/series/CPIAUCSL |

**Accessed:** October–November 2026, downloaded as CSV from each site.

**Recreating the analytic data:** Run `notebook.ipynb` from the top. It filters the EIA files to Virginia, converts all dates to YYYYMM, trims to Jan 1990–Aug 2026, fills the one missing CPI month (Oct 2025) by linear interpolation, merges everything into 440 monthly rows, and computes the inflation-adjusted total bill.

## Getting started

1. Fork this repository and clone your team's fork.
2. Replace the project-information placeholders above and in `notebook.ipynb`.
3. Add your data or complete access instructions in `data/README.md`.
4. Develop the complete analysis in `notebook.ipynb` using regular,
   descriptive Git commits.
5. Complete `final_report.docx` from the included template and keep it in the
   repository.

## Before submission

- Restart the notebook kernel and run every cell from beginning to end.
- Confirm that the report links to the repository, `notebook.ipynb`, and the
  data or stable data-access instructions.
- Confirm that all required project files are committed and pushed.
