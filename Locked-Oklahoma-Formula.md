# Locked Oklahoma Formula

> **\*2026 figures are marked UNOFFICIAL throughout this analysis.** They are the Oklahoma State Election Board's County Level Results export for the November 3, 2026 general election ([results.okelections.gov](https://results.okelections.us/OKER/?elecDate=20261103)), data last updated 11/06/2026, downloaded 11/19/2026. The Board's results site labels these "Official Results" (county election boards certified on Nov 6, 2026); they stay marked \* here by project rule. 2022 and 2024 figures are official Board results. Governor race unless a page says otherwise; denominator is total governor votes, all candidates (the Board does not publish county ballots cast). Registration: Board report vr2420, "Current Registration Statistics by County," as of Nov 1, 2022 and Nov 1, 2026. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

## Oklahoma fitted equation

```
Oklahoma equation:  ΔG = +6.06 + 0.36 × (Dem registration-share drop, points)
Four decimals:      ΔG = +6.0554 + 0.3646 × (Dem registration-share drop, points)
```

| Item | Rounded | 4 decimals |
|---|---|---|
| Constant (intercept) | +6.06\* | +6.0554\* |
| Constant standard error | 0.53 | 0.5253 |
| Multiplier (slope) | 0.36\* | 0.3646\* |
| Slope standard error | 0.06 | 0.0640 |
| R² | 0.30\* | 0.3020\* |

Fitted by least squares across all 77 counties (n = 77): 2022 to 2026\* governor race, governor-votes denominator, Nov 1 vr2420 registration (all registered voters). Registration-share drop = R 2022 − R 2026, in points. Computed twice (numpy least squares on pass A; exact-fraction normal equations on pass B raw counts); the two match to within 1e-14.

**What it means:** across Oklahoma's counties, each 1-point drop in Democratic registration share goes with about 0.36 points of ΔG\*, starting from about +6.06\* when the share does not fall. The fit explains about 30% of the county-to-county differences in ΔG\*. This line describes the county pattern; it does not prove anything. The locked formula below uses a fixed 1:1 subtraction (residual = ΔG − registration-share drop); the fitted line is shown for comparison.

**Worked example: Tulsa.** R fell from 31.18 to 28.97, a drop of 2.2115 points. Predicted ΔG = +6.0554 + 0.3646 × 2.2115 = +6.86\*. Actual ΔG = +7.15\*. Difference from the fitted line (actual − predicted) = +0.29\*. This difference is not the line-11 residual in the template below, which is ΔG minus the registration-share drop.

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total votes in the governor race (all candidates) × 100
- **R** (Democratic registration share) = Democratic registered voters ÷ total registered voters (vr2420 Total column, Nov 1 report) × 100
- **G** = S − R (Democratic over/under-performance against registration)
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (R2026 − R2022)
- **Expected loss** = R2022 − R2026 (the vote-share loss expected from the registration-share decline alone)
- **Residual** = ΔG − expected loss = S2026 − S2022 (the observed change in vote share left after the expected loss)
- **Backward-solved offset votes** = residual ÷ 100 × 2026 governor votes
- **Forward (registration-implied) expected Dem votes 2026** = 2026 governor votes × k × R2026 ÷ 100; **forward surplus** = actual Dem votes 2026 − expected
- **Backward-solved registration share** = S2026 ÷ k; **backward-solved constant** k2026 = S2026 ÷ R2026
- **Gap in votes** (Nebraska comparison line) = D2026 − D2022 × (RegDem2026 ÷ RegDem2022)

**Why race votes, not ballots.** The method's first choice is total ballots cast. The Oklahoma State Election Board's county results exports (CSV and XML) and its results site report votes by race and candidate only; they do not report ballots cast by county. So county ballots cast are **missing** for every county in 2022 and 2026, and the denominator is total governor votes in both years (the Kansas wiki made the same change). Statewide, the Board publishes a turnout percentage; turnout % × Nov 1 registration gives 1,155,911 ballots in 2022 (equal to the Board's published total) and 1,126,394\* in 2026. On that statewide basis the Democratic share of ballots was 41.69% and 45.70%\* (vs 41.79% and 45.92%\* of governor votes).

## The Oklahoma constant

Oklahoma-only, from Oklahoma statewide totals; no other state's constant is used.

| Line | Item | 2022 (official) | 2026\* |
|---|---|---|---|
| a | Democratic governor votes, statewide (Board statewide total = sum of 77 counties) | 481,904 | 514,776\* |
| b | Total governor votes, statewide | 1,153,284 | 1,120,930\* |
| c | S = a ÷ b × 100 | 41.7854 | 45.9240\* |
| d | Registered Democrats, vr2420 Grand Total (Nov 1) | 687,545 | 627,581 |
| e | Total registered, vr2420 Grand Total (Nov 1) | 2,295,906 | 2,455,735 |
| f | R = d ÷ e × 100 | 29.9466 | 25.5557 |
| g | **k = c ÷ f** | **1.3953** (k<sub>OK</sub>, the locked constant) | 1.7970\* (backward-solved) |

k<sub>OK</sub> = 1.3953 is the locked Oklahoma constant: in the 2022 baseline, each point of statewide Democratic registration share went with 1.3953 points of Democratic governor vote share. The forward step applies it to the 2026 registration share; the backward step divides the 2026 vote share by it. County rows use the same formula on the county's own 2022 numbers (county k = county S2022 ÷ county R2022), because Oklahoma's counties start far apart (county k ranges from 0.5660 in Roger Mills to 1.8643 in Harper).

## Blank template

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total votes in the governor race (all candidates) | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic registered voters (Nov 1 vr2420) | ______ | ______ |
| 5 | Total registered voters (Nov 1 vr2420) | ______ | ______ |
| 6 | R = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Expected loss = R 2022 − R 2026 | | ______ |
| 10 | Did Democratic registration fall? (line 4: 2026 < 2022) | | Yes / No |
| 11 | Residual = line 8 − line 9 | | ______ |
| 12 | Backward-solved offset votes = line 11 × line 2 (2026) ÷ 100 | | ______ |
| 13 | County constant k = line 3 (2022) ÷ line 6 (2022) | ______ | |
| 14 | Forward expected Dem votes = line 2 (2026) × line 13 × line 6 (2026) ÷ 100 | | ______ |
| 15 | Forward surplus = line 1 (2026) − line 14 | | ______ |
| 16 | Backward-solved R 2026 = line 3 (2026) ÷ line 13 | | ______ |
| 17 | Over-ballot flag: line 1 + Republican votes > ballots cast? (ballots not published by county in Oklahoma; check against line 2 and line 5) | ______ | ______ |

**Non-loss counties** (registered Democrats did not fall: Oklahoma and Canadian) get the residual shown for completeness, marked †, and statewide figures are given with them included.

## Rules for using this formula

1. **If a county lost Democratic registration, run the residual step** (lines 9 to 12). Non-loss counties are marked † and reported raw.
2. **The starting point is different in every state. Don't assume another state's numbers carry over.** Oklahoma's constant k<sub>OK</sub> = 1.3953 comes from Oklahoma's own statewide totals; its county median ΔG is +8.31\*.
3. **Always pull out the ceiling and floor counties**, and the top and bottom residual counties ([Floor and Ceiling Counties](Floor-and-Ceiling)).
4. **Mark every 2026 number with \*.**

## Worked example: Texas County

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | 712 | 1,148\* |
| 2 | Governor race total | 3,658 | 3,641\* |
| 3 | S | 19.46 | 31.53\* |
| 4 | Democratic registered | 1,626 | 1,532 |
| 5 | Total registered | 8,893 | 9,140 |
| 6 | R | 18.28 | 16.76 |
| 7 | G | +1.18 | +14.77\* |
| 8 | ΔG | | +13.59\* |
| 9 | Expected loss | | +1.52 |
| 10 | Registration fell? | | Yes |
| 11 | Residual | | +12.07\* |
| 12 | Offset votes | | +439\* |
| 13 | k | 1.0645 | |
| 14 | Forward expected Dem votes | | 650 |
| 15 | Forward surplus | | +498\* |
| 16 | Backward-solved R 2026 | | 29.62\* |
| 17 | Over-ballot flag | No | No |

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
