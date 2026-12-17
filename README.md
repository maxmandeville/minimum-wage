# Indexing and Regional Differentiation of the Federal Minimum Wage

Visualization portfolio for Data Visualization (5840), Dr. Byrne. Author: Max Mandeville. December 2026.

This repository holds the code and the interactive data story for a policy project aimed at staff on the Senate HELP and House Education and Workforce committees. The project asks what three decades of state and local minimum wages imply for a federal floor that has been $7.25 since July 2009. The policy memo and slide deck that accompany it are not part of this repository. The recommendation is to raise the federal minimum in five equal steps to $17 by 2031, then index it to median wage growth, and keep it a floor that states and cities can build on.

## What is in this folder

| File | What it is |
|---|---|
| `minimum_wage_portfolio_workflow_v46.ipynb` | Main notebook. Downloads, cleans and merges the data, builds every measure, model and chart, and exports the cleaned tables. Source of every number in the project memo, deck and web page. |
| `minimum_wage_data_story.ipynb` | Builds the interactive web page from the main notebook's cleaned tables. Does no cleaning of its own. |
| `data_story_template.html` | Layout, styles and chart code for the web page. Holds no numbers; the data story notebook fills them in. Keep it next to that notebook. |
| `output/minimum_wage_data_story.html` | The web page. One self-contained file with no outside libraries or network requests; opens in any browser. |
| `verification_log.xlsx` | Spot checks of the data against original sources (53 checks; priority A first). The Start here sheet explains how to fill it in. |
| `README.md` | This file. |

## Folder layout the notebooks expect

```
project/
├── minimum_wage_portfolio_workflow_v46.ipynb
├── minimum_wage_data_story.ipynb
├── data_story_template.html
├── data/
│   ├── raw/          downloads, one folder per source (not in this repository; created on the first run, then reused)
│   └── clean/        cleaned tables written by the main notebook (CSV)
├── output/
│   ├── figures/      charts as PNG (300 dpi) and SVG; figures/slides/ holds title-free copies for the deck
│   └── minimum_wage_data_story.html
└── fonts/            optional; see "Fonts" below
```

## How to reproduce

1. Install Python 3.10 or later with pandas, numpy, matplotlib, geopandas, statsmodels, openpyxl, xlrd, lxml and curl_cffi (cell 0.1 installs the last five).
2. Get free API keys for FRED, BLS and the Census Bureau (links in cell 0.1). The notebook asks for them through a hidden prompt, or reads the environment variables `FRED_API_KEY`, `BLS_API_KEY` and `CENSUS_API_KEY`. Never paste a key into a cell or commit one. The BLS and Census keys are optional; the FRED key is needed for the first run, because `data/raw/` is not included.
3. Open `minimum_wage_portfolio_workflow_v46.ipynb` and choose Restart and Run All (about 8 minutes on a first run, mostly downloads). It downloads every source into `data/raw/`, including three files cached in `data/raw/local/` (the UC Berkeley Labor Center inventory page and two Vaghul and Zipperer workbooks from the Equitable Growth GitHub repository), and writes `data/clean/` and `output/figures/`.
4. Open `minimum_wage_data_story.ipynb` and choose Restart and Run All. It writes `output/minimum_wage_data_story.html`.
5. The PNG files in `output/figures/` and the title-free copies in `output/figures/slides/` are the charts used in the project memo and deck. Section 8.13 of the main notebook prints every number the memo cites.

If a BLS download is blocked, cell 1.5.1 prints the URL and file name to save by hand into `data/raw/oews/`.

## Main notebook map

| Section | Contents |
|---|---|
| 0 | AI use disclosure (0.0), setup, parameters (0.3), colors and fonts (0.4) |
| 1 | Load data: minimum wages, local rates, prices, rents, wages, price levels, payroll jobs, policy attributes, boundary files |
| 2–3 | Clean, and build the state-year and locality-year panels |
| 4 | Measures: real values, premium over the federal floor, bite (minimum ÷ median wage), hours of work for rent, policy designs (4.6), jobs each design would raise (4.6.5), change by indexing status |
| 5–7 | Summaries, spatial and diffusion analysis (Moran's I, LISA, event-history model), models and sensitivity checks, limitations log |
| 8–9 | Charts (8.1–8.12c), memo numbers (8.13), extra charts and tile-grid maps (9) |
| 10–11 | Validation checks and exports; References at the end |

## Key methods and decisions

- **Snapshot.** Every rate is the one in effect on January 1. Effective state rate = the higher of the state and federal rate. New York uses the downstate rate. Where FRED lists a rate that took effect later in the year, the January 1 rate is used instead: D.C. and Oregon (July 1 increases) and Florida in 2021 ($8.65, not the $10.00 that took effect Sept. 30).
- **Real dollars.** January CPI-U, in January 2026 dollars. The 2010 reference year is the first January with the $7.25 federal rate.
- **Policy designs.** $7.25 indexed from 2010 ($10.88), flat $15, $17, $20 and $25, 50% of each state's median wage, and a three-tier design by state price level. Set in 0.3 (`HYP_FLAT_TARGETS`, `RECOMMENDED_FLOOR`).
- **Jobs raised (4.6.5).** For every state and detailed occupation in the BLS OEWS May 2025 file, the share of jobs below a floor is read off a straight line through the occupation's 10th, 25th, 50th, 75th and 90th percentile hourly wages, weighted by employment. A job counts if it pays at least the state's January 2026 minimum but less than the design's floor. Check: the method puts 48–52% of each state's jobs below its own median wage. These are jobs, not people; the self-employed and spillover raises above a new floor are not counted.
- **Recommended path.** $9.20 (2027), $11.15, $13.10, $15.05, $17.00 (2031). Against recent median wage growth, $17 in 2031 is like $13.29 at May 2025 wages: about 8.3 million jobs. The Economic Policy Institute's survey-based estimate for $17 by 2030 is 10.3 million directly affected workers.
- **Colors.** Blue for states above the federal floor (darker = higher), gray for the federal floor, orange for comparisons and the recommended design. Checked for color-vision deficiency with an OKLab simulation; every series is also labeled directly.
- **Maps.** Geographic maps for the memo and deck; equal-square tile maps on the web page, so small states are as visible as large ones.

## Fonts

Charts use Avenir Next and Baskerville when they are installed (as on a Mac) and fall back to DejaVu otherwise, so the notebook runs on any machine. To match the original look without those system fonts, add open-license Nunito Sans and Open Baskerville `.ttf` files, with their license text, to `fonts/open/`. The notebook also writes a personal copy of Avenir Next to `fonts/local_only/`; that file is licensed and is excluded from this repository.

## Data sources and terms

All data come from public sources; the notebook downloads them, and `data/raw/` is not stored here. `data/clean/` holds the cleaned and derived tables the notebooks write.

| Data | Source | Access |
|---|---|---|
| State and federal minimum wages | U.S. Department of Labor, via FRED | FRED API |
| Regional price parities | U.S. Bureau of Economic Analysis, via FRED | FRED API |
| State nonfarm payroll employment | U.S. Bureau of Labor Statistics, via FRED | FRED API |
| CPI-U | U.S. Bureau of Labor Statistics | BLS Public Data API |
| Occupational wages (OEWS) | U.S. Bureau of Labor Statistics | Downloaded tables |
| Fair market rents | HUD User | Downloaded table |
| Renter households, boundary files | U.S. Census Bureau | Census API, downloaded shapefiles |
| Local minimum wages | UC Berkeley Labor Center inventory; Vaghul and Zipperer (Washington Center for Equitable Growth) | Saved web page; GitHub workbooks |
| Preemption | Economic Policy Institute | Hand-coded in the notebook (section 1.8.2) |

Data retrieved November 28, 2026. State minimum wage, price parity and employment series from FRED are cited as the original agency via FRED (for example, "Source: U.S. Department of Labor via FRED"); the series checked on FRED carried no third-party copyright notice, and a series that gains one should be removed or cleared with its owner. BLS data carry no restriction on end use, but BLS cannot vouch for analyses built from its data after retrieval, so every figure here is the author's calculation, not a BLS product. Source and retrieval details for each chart are on the chart itself.

## Limitations

Everything is descriptive: no employment, price or poverty effects are estimated. States choose whether to index or tier, so group comparisons are associations, not effects. Tipped, youth and small-employer sub-minimums are not modeled; the federal tipped cash wage ($2.13 since 1991) deserves its own analysis. Indexing, tiers and preemption were coded by hand from statutes and secondary sources. The full list is in section 7.4 of the main notebook (`data/clean/limitations_log.csv`).

## AI use

Code in both notebooks and the web template was largely generated with Claude (Anthropic, 2026) under the author's direction, and Claude helped draft text from the author's results. The research question, choice of data and measures, design decisions and recommendation are the author's. Values from each of the eight data sources were spot-checked against the original and recorded in a verification log (`verification_log.xlsx`; checks in section 10). The full statement is in section 0.0 of the main notebook.

## License

The code, notebooks, web page and charts written for this project are released under the MIT License (see `LICENSE`). The license does not cover third-party material: the source data remain under their providers' terms (see "Data sources and terms"), and the quotation on the web page belongs to its source.

## Credits

- Alaska and Hawaii inset technique adapted from A. Rich, "Use Python Geopandas to Make a US Map with Alaska and Hawaii" (Medium, 2023).
- Web page structure inspired by Moody's data stories and the Economic Policy Institute's Minimum Wage Tracker; the design and code are original.
- Quotation on the web page and in the memo: Ben Casselman on *The Daily* (The New York Times, 2026).

## References

APA style, 7th edition. Data retrieved November 28, 2026, unless noted.

Anthropic. (2026). *Claude* [Large language model]. https://claude.ai

City of Chicago, Office of the Mayor. (2022, June). *Minimum wage increase and fair workweek changes take effect July 1, 2022* [Press release]. https://www.chicago.gov/city/en/depts/mayor/press_room/press_releases/2022/june/MinimumWageIncreaseFairWorkweekChangesJuly2022.html

Denver Auditor's Office, Denver Labor. (n.d.). *Citywide minimum wage*. Retrieved November 28, 2026, from https://denvergov.org/Government/Agencies-Departments-Offices/Agencies-Departments-Offices-Directory/Auditors-Office/Denver-Labor/Citywide-Minimum-Wage

Economic Policy Institute. (n.d.). *Worker rights preemption in the U.S.: Preemption map data* [Data set]. Retrieved November 28, 2026, from https://www.epi.org/chart/preemption-map-data/

Economic Policy Institute. (2025). *What does the Raise the Wage Act of 2025 do?* https://www.epi.org/publication/rtwa-2025-impact-fact-sheet/

Economic Policy Institute. (2026). *Minimum wage tracker* [Interactive data tool]. Retrieved November 28, 2026, from https://www.epi.org/minimum-wage-tracker/

Fair Labor Standards Act of 1938, 29 U.S.C. § 201 et seq. (1938).

National Conference of State Legislatures. (2026). *State minimum wages*. Retrieved November 28, 2026, from https://www.ncsl.org/labor-and-employment/state-minimum-wages

New York State Department of Labor. (n.d.). *History of the general hourly minimum wage in New York State*. Retrieved November 28, 2026, from https://dol.ny.gov/history-minimum-wage-new-york-state

The New York Times. (2026, November 17). Democrats promised lower prices. What can they actually do? [Audio podcast episode]. In *The Daily*. https://www.nytimes.com/2026/11/17/podcasts/the-daily/democrats-promised-lower-prices-what-can-they-actually-do.html

Oregon Bureau of Labor and Industries. (n.d.). *Minimum wage schedule*. Retrieved November 28, 2026, from https://www.oregon.gov/boli/workers/pages/minimum-wage-schedule.aspx

Seattle Office of Labor Standards. (n.d.). *Minimum wage*. Retrieved November 28, 2026, from https://www.seattle.gov/laborstandards/ordinances/minimum-wage

UC Berkeley Labor Center. (2026). *Inventory of US city and county minimum wage ordinances*. Retrieved November 28, 2026, from https://laborcenter.berkeley.edu/inventory-of-us-city-and-county-minimum-wage-ordinances/

U.S. Bureau of Economic Analysis. (2025). *Regional price parities by state* [Data set]. FRED, Federal Reserve Bank of St. Louis. Retrieved November 28, 2026, from https://www.bea.gov/data/prices-inflation/regional-price-parities-state-and-metro-area

U.S. Bureau of Labor Statistics. (2026a). *Consumer price index for all urban consumers (CPI-U)* [Data set]. https://www.bls.gov/cpi/

U.S. Bureau of Labor Statistics. (2026b). *Occupational employment and wage statistics: State occupational employment and wage estimates, May 2025* [Data set]. https://www.bls.gov/oes/tables.htm

U.S. Bureau of Labor Statistics. (2026c). *State and area employment, hours, and earnings: Total nonfarm* [Data set]. FRED, Federal Reserve Bank of St. Louis. Retrieved November 28, 2026, from https://www.bls.gov/sae/

U.S. Census Bureau. (2021). *2020 cartographic boundary files* [Data set]. https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html

U.S. Census Bureau. (2022). *American Community Survey 5-year estimates, 2016–2020: Table B25003, tenure* [Data set]. https://data.census.gov/

U.S. Department of Housing and Urban Development. (2026). *Fair market rents, 1983–2027* [Data set]. HUD User. https://www.huduser.gov/portal/datasets/fmr.html

U.S. Department of Labor. (2026). *State minimum wage rates* (FRED series STTMINWG) [Data set]. FRED, Federal Reserve Bank of St. Louis. Retrieved November 28, 2026, from https://fred.stlouisfed.org/series/STTMINWGFG

U.S. Department of Labor, Wage and Hour Division. (n.d.). *Minimum wages for tipped employees*. https://www.dol.gov/agencies/whd/state/minimum-wage/tipped

Vaghul, K., & Zipperer, B. (2016). *Historical state and sub-state minimum wage data* (Working paper). Washington Center for Equitable Growth. https://equitablegrowth.org/working-papers/historical-state-and-sub-state-minimum-wage-data/
