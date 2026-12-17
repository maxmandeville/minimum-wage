# Methods and data notes
Generated 2026-11-29 from the workflow notebook.

## Settings
- Analysis window: 1990 to 2026
- Real values: January 2026 dollars, CPI-U all items
- Full-time month: 173 hours (40 hours x 52 weeks / 12)
- Effective state minimum: the higher of the state law rate and the federal rate
- States with no state law (federal rate applies): AL, LA, MS, SC, TN

## Sources
- State and federal minimum wages: FRED (U.S. Department of Labor series)
- CPI-U: Bureau of Labor Statistics
- Low-wage (10th percentile) hourly wages: BLS Occupational Employment and Wage Statistics
- One-bedroom rents: HUD Fair Market Rents, averaged to the state
- Local minimum wages: UC Berkeley Labor Center inventory of local ordinances (https://laborcenter.berkeley.edu/inventory-of-us-city-and-county-minimum-wage-ordinances/) and Vaghul and Zipperer historical sub-state data (Washington Center for Equitable Growth)

## Known limits
- Comparisons are descriptive, not causal.
- Fair market rents are not market asking rents.
- Local minimums are as listed by the Labor Center inventory and Vaghul and Zipperer on the retrieval date; check items flagged in the locality reconciliation notes.

## Limitations log (from the notebook)
- 1 | Scope of claims | No employment, poverty or price effects are estimated; every comparison is descriptive. | Findings read as patterns and timing, not effects. | Memo wording avoids causal verbs; section 6 and 7.1 say 'association'. | 6.5, 7.1
- 2 | State minimum wage | FRED state series carry forward in some early years and may count a mid-year change on January 1; 42 state-years differ from the Vaghul-Zipperer history (2.4.3). | A few state-years are off by one step; early adoption years are least certain. | Before 2000 the VZ rate is used where the two differ (2.4.4); later differences are flagged. 7.3.3 shows the counts both ways. | 2.4, 7.3.3
- 3 | State minimum wage | January 1 snapshot ignores changes during the year, tipped and youth sub-minimums, and employer-size or industry rates. | Understates the number of rate changes; overstates how simple the rule is. | Stated in the methods note; local and tiered rates handled separately. | 3.1, 5.4, 5.5
- 4 | Indexing, tiers, preemption | Coded by hand from statutes and secondary sources; 0 states still carry an unverified indexing status or gap (). | Indexed vs. not-indexed comparisons could shift for those states. | Flag column kept; 7.1 model 5 drops them. | 1.8, 3.4, 7.1
- 5 | Local minimum wages | Three cities are hand-coded (largest-employer tier) with unverified rows for Seattle 2025 and Chicago 2022-23; California is a single current snapshot. | City premiums may be off by a step in those years; no California history. | Timing statements limited to the three cities; marked 'verify'. | 1.2.3, 5.5
- 6 | Bite | OEWS state median covers all occupations, 2001-2025 only; the state median is not the median of low-wage workers or of a city. | Bite is comparable across states, not a measure of who is affected. | Bite charts restricted to 2001-2025; local bite uses the state median and says so. | 4.4
- 7 | Housing cost | HUD one-bedroom Fair Market Rent is a policy rent standard, not average market rent; renter weights are fixed at 2020. | Hours-to-afford are a consistent index, not exact rents paid. | Weights fixed to avoid drift; coverage checked per state. | 2.6.3, 4.5
- 8 | Cost level | BEA regional price parities start in 2008, are state-level and include rents; no metro price index is used. | Cost-level work cannot reach before 2008 or inside a state. | Cross-sections only; 7.2 repeats them year by year. | 2.6.4, 7.2
- 9 | Prices | National CPI-U deflates every state; no regional CPI is loaded; the 2025 annual average is blank (a month is missing). | Real values use national, not local, price change. | January values used; 7.3.1 tests CPI-W, shelter and averages. | 2.6.1, 7.3
- 10 | Employment weights | CES payroll jobs count all jobs, not minimum-wage workers; 2026 is a partial-year average. | Coverage shares are shares of jobs, not of affected workers. | Wording says 'jobs'; partial years flagged. | 2.6.4, 5.2
- 11 | Hypothetical designs | Designs count states and job shares; they do not count workers or model employment or prices. | Cannot say how many workers would gain or what would happen to hours. | Memo reports state counts and says why. | 4.6, 5.6
- 12 | Spatial and diffusion | Alaska and Hawaii are excluded from spatial statistics; 49 units and 20 events give low power; permutation p-values are not corrected for multiple tests. | Cluster labels are screens; a null neighbor effect may reflect low power. | Results reported with intervals and described as consistent or not, never as proof. | 6
- 13 | Spatial unit (MAUP) | States are the mapping and clustering unit because policy is set there; sub-state floors (cities, tiers) are invisible in state maps, and Moran's I and LISA labels would change with other shapes. 6.2.1 compares states with Census divisions. | A state value is a floor, not what every worker faces; cluster labels depend on the unit chosen. | Local floors and tiered states are overlaid on the maps; fixed class breaks; division-level scale check; geographic shapes with call-outs for small units. | 3.3, 6.2.1, 8.4
- 14 | Policy attribution | States choose whether to index, tier or preempt; groups differ in income and politics. | Group differences in 4.7, 5.3 and 7.1 are not effects of the policy. | Descriptive wording; sensitivity models show how estimates move. | 4.7, 5.3, 7.1