# Oklahoma 2022 vs 2026 Governor Race: ΔG Method and Reverse Factoring

**Staged draft, built Nov 19 2026 (America/Chicago). Not yet published.**

> **\*2026 figures are marked UNOFFICIAL throughout this analysis.** They are the Oklahoma State Election Board's County Level Results export for the November 3, 2026 general election ([results.okelections.gov](https://results.okelections.us/OKER/?elecDate=20261103)), data last updated 11/06/2026, downloaded 11/19/2026. The Board's results site labels these "Official Results" (county election boards certified on Nov 6, 2026); they stay marked \* here by project rule. 2022 and 2024 figures are official Board results. Governor race unless a page says otherwise; denominator is total governor votes, all candidates (the Board does not publish county ballots cast). Registration: Board report vr2420, "Current Registration Statistics by County," as of Nov 1, 2022 and Nov 1, 2026. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki), the origin of the ΔG method. This wiki applies the same county-by-county arithmetic to all 77 Oklahoma counties, using Oklahoma State Election Board numbers only, and runs the reverse factoring in both directions: a forward surplus (registration-implied expected Democratic vote vs. actual) and a backward solve (the registration share and constant implied by the actual result). The constant is Oklahoma's own, derived from Oklahoma statewide totals.

## Pages

Start with the Cedar County audit in Nebraska. That is where the method began. The Oklahoma pages then build up from one county (Texas County) to the six largest counties, to all 77 counties, and to the formula.

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method started
2. [Bottom-Up Reverse Math](Reverse-Math): Texas County → the six largest counties → all 77, the expected-loss residual, the forward surplus and the backward solve
3. [Locked Oklahoma Formula](Locked-Oklahoma-Formula): the equations, how the Oklahoma constant is derived, and a blank fill-in template
4. [Floor and Ceiling Counties](Floor-and-Ceiling): the counties at the top and bottom of ΔG and of the residual, and the over-ballot check
5. [Graphs](Graphs): county slope chart, forward-fit scatter, ΔG and residual bars by population, stacked share bars, backward-solve scatter
6. [Oklahoma County PDF Information](Oklahoma-County-PDF-Information): 77-county PDF of Democratic registration, Democratic governor votes and total governor votes, 2022 vs 2026\*, with download link

## Statewide at a glance

| Measure | 2022 (official) | 2026\* | Change | 2024 presidential (context, official) |
|---|---|---|---|---|
| Democratic registration (Nov 1) | 687,545 | 627,581 | −59,964 (−8.7%) | 659,061 |
| Total registration (Nov 1) | 2,295,906 | 2,455,735 | +159,829 | 2,442,211 |
| Democratic votes | 481,904 (Hofmeister) | 514,776\* (Munson) | +32,872\* | 499,599 (Harris) |
| Total votes in the race, all candidates | 1,153,284 (4 candidates) | 1,120,930\* (5 candidates) | −32,354\* | 1,566,173 |
| Total ballots cast, statewide † | 1,155,911 | 1,126,394\* | −29,517\* | 1,573,274 |
| Democratic share of race votes (S) | 41.79% | 45.92%\* | +4.14 pts\* | 31.90% |
| Democratic share of ballots cast † | 41.69% | 45.70%\* | +4.01 pts\* | 31.76% |
| Democratic registration share (R) | 29.95% | 25.56% | −4.39 pts | 26.99% |
| G = S − R (over/under-performance) | +11.84 | +20.37\* | ΔG +8.53\* | +4.91 |
| Expected loss = R2022 − R2026 | | | +4.39 pts | |
| **Residual = ΔG − expected loss** | | | **+4.14 pts\*** | |

† The Board does not publish ballots cast by county. The statewide figure is the Board's published statewide turnout percentage (50.34662% in 2022, 45.867897% in 2026, 64.42007% in 2024) × Nov 1 total registration; the 2022 result, 1,155,911, equals the Board's published 2022 total ballots cast. County pages use the race-total denominator.

## County results in brief

- **ΔG rose in all 77 counties.** County median ΔG +8.31\* (mean +8.66\*), from +0.54\* (Harper) to +18.92\* (Harmon). Democratic registration share fell in all 77 counties; registered Democrats fell in 75 of 77 (the exceptions, the non-loss counties, are Oklahoma and Canadian).
- **Residual (ΔG minus expected loss)** is positive in 53 counties and negative in 24. County median +2.39\*, range −6.46\* (Coal) to +12.07\* (Texas).
- **Top 5 residual:** Texas +12.07\*, Canadian +7.41\*, Roger Mills +6.89\*, Oklahoma +6.40\*, Kingfisher +5.24\*.
- **Bottom 5 residual:** Coal −6.46\*, Adair −5.31\*, Pushmataha −4.35\*, McCurtain −4.12\*, Johnston −3.77\*.
- **Ceiling counties** (five largest ΔG): Harmon +18.92\*, Roger Mills +15.28\*, Love +14.58\*, Texas +13.59\*, Coal +12.87\*. **Floor counties** (five smallest ΔG): Harper +0.54\*, Pontotoc +3.54\*, Major +4.49\*, Delaware +4.91\*, Washington +5.05\*.
- **Oklahoma constant:** k<sub>OK</sub> = S ÷ R from Oklahoma statewide 2022 totals = 41.7854% ÷ 29.9466% = **1.3953** Democratic vote-share points per point of Democratic registration share. In 2026\* the same ratio is 1.7970.
- **Forward surplus (statewide):** at k<sub>OK</sub> and the Nov 1, 2026 registration share, the registration-implied Democratic governor vote is 399,709; actual 514,776\*; surplus **+115,067\***.
- **Backward solve (statewide):** the 2026\* result implies a Democratic registration share of 32.91% at k<sub>OK</sub> (actual 25.56%, gap +7.36 pts), about 808,247 registered Democrats vs. 627,581 on the rolls. Backward-solved offset votes (residual × 2026 race total): +46,391\* pooled, +41,760\* summed over counties.
- **Over-ballot check:** no county has Democratic + Republican governor votes above the governor-race total, and no county has more governor votes than registered voters, in either year. A check against county ballots cast cannot be run because the Board does not publish county ballots cast (see [Floor and Ceiling](Floor-and-Ceiling#over-ballot-check)).

## Read this before using the numbers

- **Oklahoma's registration drop is large and uneven.** Statewide Democratic registration fell 59,964 (−8.7%) while total registration rose. The losses are deepest in southeastern counties with many long-time registered Democrats who already voted Republican for governor in 2022 (for example Coal, where registered Democrats fell 1,823 → 1,097). In those counties the expected loss is large and ΔG is large mostly because R fell, not because S rose; the residual separates the two.
- **The field changed.** 2022 had four governor candidates (Stitt R, Hofmeister D, Bruno L, Yen I). 2026 had five (Mazzei R, Munson D, and three independents). The race-total denominator includes all of them.
- **Registered Democrats are not the only people who vote for Democrats.** Independents and Libertarians were 21.3% of Nov 1, 2026 registrants.
- **A large residual is not evidence of altered votes.** Candidate choice, crossover voting, turnout differences and list maintenance all move these numbers; the arithmetic cannot separate them.
- **2026 is marked unofficial (\*)** everywhere on these pages.

## Verification

Every county figure was computed twice by two independently written programs: pass A (pandas; the Board's County Level Results **CSV** export; registration parsed from `pdftotext -layout`) and pass B (plain Python with exact fractions; the Board's separate County Level Results **XML** export; registration parsed from pdfplumber word positions). 77 counties × 40 fields = 3,080 figures compared: **0 mismatches**. County sums equal the Board's statewide totals in all three elections (governor 2022 1,153,284, governor 2026 1,120,930\*, president 2024 1,566,173) and the vr2420 Grand Total lines (Democrats 687,545 / 627,581; total 2,295,906 / 2,455,735). Reports are in the repo's `verification/` folder.

## Sources

All election and registration numbers come from the Oklahoma State Election Board. Population (sort order and size slope only) is from the U.S. Census Bureau. Retrieved Nov 19, 2026 (America/Chicago).

| Data | Status / as of | URL |
|---|---|---|
| 2022 general, County Level Results (CSV and XML export) | Official; Board data last updated 12/05/2022 | https://results.okelections.us/OKER/?elecDate=20221108 (Export menu), via https://oklahoma.gov/elections/elections-results/election-results/2022-election-results/2022-november-general-election.html |
| 2024 general, County Level Results (context) | Official; last updated 11/08/2024 | https://results.okelections.us/OKER/?elecDate=20241105 |
| 2026 general, County Level Results | **Marked UNOFFICIAL\*** here; Board site says "Official Results"; last updated 11/06/2026 | https://results.okelections.us/OKER/?elecDate=20261103, via https://oklahoma.gov/elections/elections-results/election-results/2026-election-results/november-general-election.html |
| Statewide turnout % (statewide ballots cast) | Board results site, each election | same results pages |
| Voter registration by county and party, Nov 1, 2022 (vr2420, run 11/1/2022 3:09 AM) | Board report | https://oklahoma.gov/content/dam/ok/en/elections/voter-registration-statistics/2022-vr-statistics/vrstats-county-nov1-2022.pdf |
| Voter registration by county and party, Nov 1, 2024 (vr2420, run 11/1/2024 9:39 AM) | Board report | https://oklahoma.gov/content/dam/ok/en/elections/voter-registration-statistics/2024-vr-statistics/vrstats-county-nov1-2024.pdf |
| Voter registration by county and party, Nov 1, 2026 (vr2420, run 11/1/2026 3:05 AM) | Board report | https://oklahoma.gov/content/dam/ok/en/elections/voter-registration-statistics/2026-vr-statistics/2026-11-01-vrstats-county.pdf |
| Review of 2026 results-reporting issues, Cleveland and Comanche counties (Nov 13, 2026) | Board report | https://oklahoma.gov/content/dam/ok/en/elections/election-results/2026-election-results/20261103-reporting-issues-review.pdf |
| County population, July 1, 2025 | Census Vintage 2025 | https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv |
