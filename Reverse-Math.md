# Bottom-Up Reverse Math

> **\*2026 figures are marked UNOFFICIAL throughout this analysis.** They are the Oklahoma State Election Board's County Level Results export for the November 3, 2026 general election ([results.okelections.gov](https://results.okelections.us/OKER/?elecDate=20261103)), data last updated 11/06/2026, downloaded 11/19/2026. The Board's results site labels these "Official Results" (county election boards certified on Nov 6, 2026); they stay marked \* here by project rule. 2022 and 2024 figures are official Board results. Governor race unless a page says otherwise; denominator is total governor votes, all candidates (the Board does not publish county ballots cast). Registration: Board report vr2420, "Current Registration Statistics by County," as of Nov 1, 2022 and Nov 1, 2026. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels, from one county up to the whole state, then the reverse factoring in both directions with Oklahoma's own constant. The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska. Denominator: total governor votes, all candidates, both years.

## Step 1: Texas County (largest residual)

| Step | Value |
|---|---|
| Democratic share of governor votes (S) | 19.46% (2022: 712 of 3,658) → 31.53%\* (2026: 1,148 of 3,641\*): **+12.07 points\*** |
| Democratic registration share (R) | 18.28% (1,626 of 8,893) → 16.76% (1,532 of 9,140): **−1.52 points** |
| G 2022 = S − R | +1.18 |
| G 2026\* | +14.77\* |
| ΔG = G 2026 − G 2022 | **+13.59\*** |
| Expected loss = R 2022 − R 2026 | +1.52 |
| Residual = ΔG − expected loss | +13.59 − 1.52 = **+12.07\*** (= change in S) |
| Backward-solved offset votes = residual × 2026 gov votes ÷ 100 | +12.07 × 3,641 ÷ 100 = **+439\*** |
| Forward: county constant k = S2022 ÷ R2022 | 19.4642 ÷ 18.2840 = 1.0645 |
| Forward: registration-implied expected Dem votes 2026 = gov votes 2026 × k × R2026 ÷ 100 | 3,641 × 1.0645 × 16.7615 ÷ 100 = 650 |
| Forward surplus = actual − expected | 1,148 − 650 = **+498\*** |
| Backward: registration share implied by the 2026 result = S2026 ÷ k | 31.5298 ÷ 1.0645 = **29.62%\*** vs actual 16.76% (gap +12.86 pts) |

## Step 2: the six largest counties

Largest to smallest population.

| County | Population | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026\* | Total gov votes 2022 → 2026\* | G 2022 | G 2026\* | ΔG\* | Expected loss | Residual\* |
|---|---|---|---|---|---|---|---|---|---|
| Oklahoma | 822,125 | 160,291 → 160,569 | 122,996 → 141,480 | 222,554 → 229,421 | +19.41 | +27.72 | +8.31 | +1.91 | +6.40 |
| Tulsa | 698,782 | 118,261 → 117,217 | 95,396 → 103,881 | 194,095 → 192,063 | +17.97 | +25.12 | +7.15 | +2.21 | +4.94 |
| Cleveland | 303,973 | 53,722 → 52,457 | 47,356 → 49,852 | 91,279 → 90,196 | +20.92 | +26.58 | +5.66 | +2.27 | +3.39 |
| Canadian | 187,189 | 19,918 → 22,904 | 19,306 → 24,951 | 50,214 → 54,410 | +17.47 | +25.72 | +8.25 | +0.84 | +7.41 |
| Comanche | 122,158 | 20,510 → 18,450 | 10,293 → 11,614 | 23,580 → 24,050 | +9.50 | +19.26 | +9.77 | +5.13 | +4.64 |
| Rogers | 102,197 | 12,782 → 11,652 | 10,527 → 11,221 | 33,933 → 32,198 | +10.30 | +17.64 | +7.34 | +3.51 | +3.83 |

Oklahoma and Canadian are the state's only two non-loss counties (registered Democrats rose); their registration share still slipped because total registration grew faster.

## Step 3: all 77 counties

| Group | Counties | Dem vote share | Dem registration share | Vote-share change\* | Reg-share change | Pooled ΔG\* | County median ΔG\* (range) | County median residual\* |
|---|---|---|---|---|---|---|---|---|
| Six largest counties | 6 | 49.68% → 55.11% | 31.69% → 29.36% | +5.43 | −2.33 | +7.76 | +7.80 (+5.66 to +9.77) | +4.79 |
| Other counties | 71 | 32.74% → 34.45% | 27.98% → 21.24% | +1.71 | −6.74 | +8.45 | +8.43 (+0.54 to +18.92) | +1.86 |
| All Oklahoma counties | 77 | 41.79% → 45.92% | 29.95% → 25.56% | +4.14 | −4.39 | +8.53 | +8.31 (+0.54 to +18.92) | +2.39 |

- ΔG rose in all 77 counties. County-level SD of ΔG: 2.71 points.
- **Size slope:** ΔG = 13.68 −1.16 × log10(population) (R² = 0.051, p = 0.049). County size explains little of the spread in Oklahoma.

## Expected-Loss Residual and Backward-Solved Offset Votes (NE/IA/SD/KS method)

The formulas, exactly as the sister wikis define them (Nebraska `regdrop`/`resid`/`unexpl_votes`; Iowa `reg_share_loss`/`residual`/`residual_votes`; South Dakota "residual = ΔG − registration-share drop"; Kansas expected-loss layer):

- **Expected loss** (points) = Dem registration share 2022 − Dem registration share 2026
- **Residual** (points) = ΔG − expected loss = Dem share of governor votes 2026 − Dem share of governor votes 2022
- **Backward-solved offset votes** = residual ÷ 100 × 2026 total governor votes = 2026 Dem votes − (2022 Dem share × 2026 total governor votes)

Statewide (pooled): expected loss +4.39 pts (R 29.95% → 25.56%), ΔG +8.53\*, residual **+4.14\***. Offset votes +4.14 × 1,120,930 ÷ 100 = **+46,391\*** pooled; county sum +41,760\*. County residual: median +2.39\*, mean +1.52\*, SD 3.44; positive in 53, negative in 24.

**Registration constant** (South Dakota's check, fitted on Oklahoma's 77 counties): ΔG = 6.06 +0.36 × expected loss (slope SE 0.06, R² 0.302). In Oklahoma about a third of a point of ΔG comes with each point of registration-share decline, well short of the one-for-one a pure registration effect would give.

## Forward surplus (registration-implied expected Democratic vote vs actual)

- **Oklahoma constant** k<sub>OK</sub> = statewide S2022 ÷ statewide R2022 = 41.7854% ÷ 29.9466% = **1.3953** (derivation on [Locked Oklahoma Formula](Locked-Oklahoma-Formula#the-oklahoma-constant)).
- **Statewide:** expected Dem votes 2026 = 1,120,930 × 1.3953 × 25.5557% = 399,709. Actual 514,776\*. **Forward surplus +115,067\*.**
- **County level:** each county uses its own 2022 ratio k = S2022 ÷ R2022 (the same formula as k<sub>OK</sub>, applied to the county), so the county's 2022 starting point carries forward. Sum of county forward surpluses: +99,298\*. County range +30 (Harper) to +21,445 (Oklahoma).

## Backward solve (registration share and constant implied by actual results)

- **Statewide:** registration share implied by the 2026\* result at k<sub>OK</sub> = 45.9240 ÷ 1.3953 = **32.91%** vs actual 25.56%: gap **+7.36 pts**, i.e. about 808,247 registered Democrats implied vs 627,581 on the Nov 1, 2026 rolls (+180,666).
- **Constant implied by the 2026 result:** k2026 = S2026 ÷ R2026 = 45.9240 ÷ 25.5557 = **1.7970** (vs 1.3953 in 2022; 2024 presidential 1.1821).
- **County level:** backward-solved R2026 = S2026 ÷ county k; median gap +7.65 pts, range +1.56 (Harper) to +20.96 (Harmon).

## Oklahoma-only fitted constants (Kansas-style forward fit)

Least squares across the 77 counties, Oklahoma data only: **G = m × (R/100) + b**.

| Fit | n | m (multiplier) | b (offset, pts) | R² | Residual SD (pts) | Counties within ±2 / ±5 pts |
|---|---|---|---|---|---|---|
| 2022 (official) | 77 | -53.80 (95% CI -72.47 to -35.13) | 17.85 (12.34 to 23.36) | 0.305 | 7.18 | 15 / 47 |
| 2026\* | 77 | -15.78 (-43.85 to 12.28) | 14.66 (8.53 to 20.79) | 0.016 | 7.17 | 14 / 41 |

In 2022, counties with more registered Democrats had a lower G (the multiplier is negative: high-registration southeastern counties voted well below their Democratic registration). In 2026\* that slope nearly disappears (R² 0.016), because registration share fell most where it had been highest.

## Top and bottom counties by residual

Five highest residuals:

| County | Population | Dem reg share 2022 → 2026 | Expected loss (pts) | ΔG\* | Residual\* (pts) | Gov votes 2026\* | Backward-solved offset votes\* | Forward expected Dem votes 2026 | Forward surplus\* | Backward-solved R2026\* |
|---|---|---|---|---|---|---|---|---|---|---|
| Texas | 20,322 | 18.28% → 16.76% | +1.52 | +13.59 | +12.07 | 3,641 | +439 | 650 | +498 | 29.62% |
| Canadian † | 187,189 | 20.98% → 20.14% | +0.84 | +8.25 | +7.41 | 54,410 | +4,032 | 20,077 | +4,874 | 25.02% |
| Roger Mills | 3,259 | 25.57% → 17.18% | +8.38 | +15.28 | +6.89 | 1,100 | +76 | 107 | +128 | 37.75% |
| Oklahoma † | 822,125 | 35.86% → 33.95% | +1.91 | +8.31 | +6.40 | 229,421 | +14,689 | 120,035 | +21,445 | 40.01% |
| Kingfisher | 15,795 | 15.98% → 12.79% | +3.19 | +8.43 | +5.24 | 4,465 | +234 | 820 | +439 | 19.63% |

Five lowest residuals:

| County | Population | Dem reg share 2022 → 2026 | Expected loss (pts) | ΔG\* | Residual\* (pts) | Gov votes 2026\* | Backward-solved offset votes\* | Forward expected Dem votes 2026 | Forward surplus\* | Backward-solved R2026\* |
|---|---|---|---|---|---|---|---|---|---|---|
| Coal | 5,436 | 47.67% → 28.34% | +19.33 | +12.87 | −6.46 | 1,497 | −97 | 256 | +78 | 36.97% |
| Adair | 19,828 | 35.04% → 24.40% | +10.64 | +5.33 | −5.31 | 4,814 | −256 | 1,217 | +275 | 29.91% |
| Pushmataha | 10,807 | 39.76% → 24.06% | +15.70 | +11.35 | −4.35 | 3,045 | −133 | 486 | +185 | 33.20% |
| McCurtain | 30,744 | 36.63% → 23.50% | +13.13 | +9.01 | −4.12 | 6,761 | −278 | 1,215 | +401 | 31.24% |
| Johnston | 10,448 | 35.29% → 23.77% | +11.52 | +7.75 | −3.77 | 2,597 | −98 | 512 | +150 | 30.75% |

![Residual after the expected loss, by population](images/OK_Expected_Loss_Residual_Bars_by_Population.png)

*Residual (ΔG minus expected loss) for all 77 counties, largest to smallest population. Orange: top 5. Blue: bottom 5. Hatched: non-loss counties.*

> **Hypothesis label.** Turning the residual or the forward surplus into "offset votes" and calling them injected, switched or offset votes is a hypothesis the arithmetic cannot test. The same numbers reflect candidate choice, crossover voting by Republicans and Independents, turnout changes, registration-list maintenance and any other cause. Candidate votes are not turnout, and registered Democrats are not the only people who vote for Democrats.

## All 77 counties

Largest to smallest population. † = non-loss county (registered Democrats did not fall).

| County | Population | Dem gov votes 2022 | Gov votes 2022 | Dem reg 2022 | Total reg 2022 | G 2022 | Dem gov votes 2026\* | Gov votes 2026\* | Dem reg 2026 | Total reg 2026 | G 2026\* | ΔG\* | Expected loss | Residual\* | Offset votes\* | Forward surplus\* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Oklahoma † | 822,125 | 122,996 | 222,554 | 160,291 | 447,014 | +19.41 | 141,480 | 229,421 | 160,569 | 472,993 | +27.72 | +8.31 | +1.91 | +6.40 | +14,689 | +21,445 |
| Tulsa | 698,782 | 95,396 | 194,095 | 118,261 | 379,321 | +17.97 | 103,881 | 192,063 | 117,217 | 404,678 | +25.12 | +7.15 | +2.21 | +4.94 | +9,484 | +16,180 |
| Cleveland | 303,973 | 47,356 | 91,279 | 53,722 | 173,535 | +20.92 | 49,852 | 90,196 | 52,457 | 182,859 | +26.58 | +5.66 | +2.27 | +3.39 | +3,058 | +6,490 |
| Canadian † | 187,189 | 19,306 | 50,214 | 19,918 | 94,939 | +17.47 | 24,951 | 54,410 | 22,904 | 113,750 | +25.72 | +8.25 | +0.84 | +7.41 | +4,032 | +4,874 |
| Comanche | 122,158 | 10,293 | 23,580 | 20,510 | 60,050 | +9.50 | 11,614 | 24,050 | 18,450 | 63,556 | +19.26 | +9.77 | +5.13 | +4.64 | +1,116 | +2,691 |
| Rogers | 102,197 | 10,527 | 33,933 | 12,782 | 61,677 | +10.30 | 11,221 | 32,198 | 11,652 | 67,693 | +17.64 | +7.34 | +3.51 | +3.83 | +1,232 | +2,925 |
| Wagoner | 93,263 | 8,846 | 26,870 | 11,413 | 48,810 | +9.54 | 9,965 | 26,754 | 11,007 | 56,517 | +17.77 | +8.23 | +3.91 | +4.33 | +1,157 | +2,629 |
| Payne | 83,889 | 10,561 | 22,138 | 12,311 | 43,575 | +19.45 | 10,733 | 20,669 | 11,069 | 45,724 | +27.72 | +8.27 | +4.04 | +4.22 | +873 | +2,284 |
| Pottawatomie | 75,102 | 7,651 | 20,713 | 11,144 | 41,084 | +9.81 | 7,815 | 20,255 | 9,526 | 44,363 | +17.11 | +7.30 | +5.65 | +1.64 | +333 | +1,892 |
| Creek | 74,967 | 6,816 | 22,350 | 9,561 | 42,911 | +8.22 | 6,957 | 20,689 | 8,330 | 46,261 | +15.62 | +7.40 | +4.27 | +3.13 | +648 | +1,858 |
| Muskogee | 66,708 | 7,517 | 17,796 | 14,720 | 37,842 | +3.34 | 7,282 | 16,304 | 12,082 | 39,025 | +13.70 | +10.36 | +7.94 | +2.42 | +395 | +1,801 |
| Garfield | 61,779 | 4,960 | 16,214 | 6,223 | 32,837 | +11.64 | 5,271 | 14,818 | 5,700 | 34,528 | +19.06 | +7.42 | +2.44 | +4.98 | +738 | +1,322 |
| Grady | 59,128 | 5,163 | 17,825 | 7,398 | 34,501 | +7.52 | 5,472 | 16,907 | 6,189 | 37,467 | +15.85 | +8.32 | +4.92 | +3.40 | +575 | +1,700 |
| Logan | 55,473 | 5,517 | 17,019 | 6,467 | 31,120 | +11.64 | 6,554 | 17,886 | 6,367 | 36,287 | +19.10 | +7.46 | +3.23 | +4.23 | +756 | +1,658 |
| Washington | 54,037 | 5,578 | 17,151 | 6,769 | 34,348 | +12.82 | 5,701 | 16,096 | 6,159 | 35,079 | +17.86 | +5.05 | +2.15 | +2.90 | +466 | +1,037 |
| Bryan | 51,367 | 3,941 | 11,467 | 7,689 | 25,631 | +4.37 | 3,617 | 11,532 | 6,540 | 30,747 | +10.09 | +5.73 | +8.73 | −3.00 | −346 | +807 |
| Le Flore | 50,196 | 3,377 | 12,141 | 8,734 | 28,509 | −2.82 | 2,998 | 11,401 | 6,403 | 30,569 | +5.35 | +8.17 | +9.69 | −1.52 | −173 | +830 |
| McClain | 49,647 | 4,458 | 15,046 | 5,545 | 27,232 | +9.27 | 4,767 | 14,886 | 4,953 | 31,197 | +16.15 | +6.88 | +4.49 | +2.39 | +356 | +1,328 |
| Cherokee | 49,196 | 6,481 | 13,545 | 11,101 | 26,744 | +6.34 | 6,014 | 12,548 | 9,152 | 28,957 | +16.32 | +9.98 | +9.90 | +0.08 | +10 | +1,442 |
| Carter | 48,910 | 4,332 | 13,408 | 9,162 | 30,984 | +2.74 | 3,980 | 12,144 | 7,127 | 31,800 | +10.36 | +7.62 | +7.16 | +0.46 | +56 | +1,006 |
| Osage | 46,794 | 5,656 | 15,105 | 8,617 | 28,624 | +7.34 | 5,987 | 14,297 | 7,497 | 30,265 | +17.10 | +9.76 | +5.33 | +4.43 | +634 | +1,582 |
| Stephens | 44,310 | 3,580 | 13,116 | 6,308 | 27,523 | +4.38 | 3,353 | 12,060 | 4,842 | 28,204 | +10.63 | +6.26 | +5.75 | +0.51 | +61 | +887 |
| Kay | 43,490 | 4,204 | 12,532 | 5,756 | 25,519 | +10.99 | 4,420 | 11,808 | 5,026 | 26,377 | +18.38 | +7.39 | +3.50 | +3.89 | +459 | +1,074 |
| Pittsburg | 43,320 | 3,973 | 12,691 | 9,284 | 27,170 | −2.86 | 3,606 | 11,764 | 6,636 | 27,773 | +6.76 | +9.62 | +10.28 | −0.65 | −77 | +1,031 |
| Delaware | 41,910 | 3,947 | 13,218 | 6,301 | 25,875 | +5.51 | 3,351 | 11,761 | 5,171 | 28,613 | +10.42 | +4.91 | +6.28 | −1.37 | −161 | +745 |
| Sequoyah | 40,842 | 3,329 | 10,274 | 7,992 | 23,603 | −1.46 | 2,786 | 9,281 | 5,695 | 25,179 | +7.40 | +8.86 | +11.24 | −2.38 | −221 | +777 |
| Mayes | 40,416 | 4,205 | 12,650 | 6,634 | 23,764 | +5.32 | 3,951 | 11,478 | 5,316 | 25,865 | +13.87 | +8.54 | +7.36 | +1.18 | +136 | +1,142 |
| Pontotoc | 38,528 | 5,068 | 11,205 | 7,670 | 22,476 | +11.10 | 4,385 | 10,575 | 6,394 | 23,843 | +14.65 | +3.54 | +7.31 | −3.76 | −398 | +626 |
| Okmulgee | 37,241 | 4,186 | 10,635 | 7,762 | 21,047 | +2.48 | 3,906 | 9,606 | 6,319 | 22,345 | +12.38 | +9.90 | +8.60 | +1.30 | +125 | +1,007 |
| Lincoln | 35,278 | 3,131 | 11,098 | 4,524 | 20,670 | +6.33 | 3,118 | 10,358 | 3,615 | 22,316 | +13.90 | +7.58 | +5.69 | +1.89 | +196 | +955 |
| McCurtain | 30,744 | 2,311 | 8,248 | 6,150 | 16,791 | −8.61 | 1,616 | 6,761 | 4,209 | 17,910 | +0.40 | +9.01 | +13.13 | −4.12 | −278 | +401 |
| Ottawa | 30,438 | 2,649 | 7,688 | 5,600 | 18,099 | +3.52 | 2,522 | 6,945 | 4,426 | 18,913 | +12.91 | +9.40 | +7.54 | +1.86 | +129 | +712 |
| Custer | 28,175 | 2,461 | 7,492 | 3,866 | 15,801 | +8.38 | 2,738 | 7,208 | 3,257 | 15,822 | +17.40 | +9.02 | +3.88 | +5.14 | +370 | +746 |
| Garvin | 26,377 | 2,296 | 8,122 | 4,356 | 16,126 | +1.26 | 1,998 | 6,994 | 3,388 | 16,680 | +8.26 | +7.00 | +6.70 | +0.30 | +21 | +511 |
| Caddo | 26,130 | 2,668 | 7,062 | 5,280 | 14,154 | +0.48 | 2,712 | 6,449 | 4,310 | 14,450 | +12.23 | +11.75 | +7.48 | +4.27 | +276 | +764 |
| Jackson | 24,764 | 1,450 | 5,502 | 3,027 | 12,625 | +2.38 | 1,475 | 5,022 | 2,553 | 13,615 | +10.62 | +8.24 | +5.22 | +3.02 | +151 | +440 |
| Seminole | 23,441 | 2,050 | 5,861 | 4,318 | 12,587 | +0.67 | 1,949 | 5,337 | 3,321 | 12,832 | +10.64 | +9.97 | +8.42 | +1.54 | +82 | +541 |
| Beckham | 22,159 | 1,240 | 5,480 | 2,476 | 11,786 | +1.62 | 1,288 | 4,785 | 1,875 | 11,902 | +11.16 | +9.54 | +5.25 | +4.29 | +205 | +476 |
| Texas | 20,322 | 712 | 3,658 | 1,626 | 8,893 | +1.18 | 1,148 | 3,641 | 1,532 | 9,140 | +14.77 | +13.59 | +1.52 | +12.07 | +439 | +498 |
| Adair | 19,828 | 1,896 | 5,222 | 3,855 | 11,001 | +1.27 | 1,492 | 4,814 | 2,882 | 11,812 | +6.59 | +5.33 | +10.64 | −5.31 | −256 | +275 |
| Woodward | 19,827 | 1,225 | 5,377 | 1,705 | 11,189 | +7.54 | 1,292 | 4,740 | 1,394 | 11,184 | +14.79 | +7.25 | +2.77 | +4.48 | +212 | +409 |
| McIntosh | 19,758 | 2,300 | 6,476 | 5,297 | 12,366 | −7.32 | 1,895 | 5,744 | 3,838 | 12,999 | +3.47 | +10.79 | +13.31 | −2.52 | −145 | +489 |
| Marshall | 16,255 | 1,312 | 4,391 | 2,625 | 9,279 | +1.59 | 1,199 | 4,508 | 2,047 | 10,618 | +7.32 | +5.73 | +9.01 | −3.28 | −148 | +281 |
| Pawnee | 16,029 | 1,554 | 5,047 | 2,435 | 9,550 | +5.29 | 1,545 | 4,554 | 1,901 | 10,252 | +15.38 | +10.09 | +6.95 | +3.14 | +143 | +525 |
| Kingfisher | 15,795 | 1,121 | 4,883 | 1,390 | 8,698 | +6.98 | 1,259 | 4,465 | 1,222 | 9,555 | +15.41 | +8.43 | +3.19 | +5.24 | +234 | +439 |
| Atoka | 14,609 | 1,011 | 3,921 | 2,970 | 7,842 | −12.09 | 741 | 3,314 | 1,960 | 8,428 | −0.90 | +11.19 | +14.62 | −3.42 | −113 | +216 |
| Craig | 14,518 | 1,492 | 4,485 | 2,949 | 8,314 | −2.20 | 1,265 | 3,905 | 2,141 | 8,613 | +7.54 | +9.74 | +10.61 | −0.87 | −34 | +355 |
| Choctaw | 14,059 | 1,084 | 4,050 | 3,390 | 8,891 | −11.36 | 869 | 3,534 | 2,514 | 9,260 | −2.56 | +8.80 | +10.98 | −2.18 | −77 | +195 |
| Murray | 13,805 | 1,398 | 4,251 | 3,036 | 8,160 | −4.32 | 1,195 | 3,835 | 2,276 | 8,782 | +5.24 | +9.56 | +11.29 | −1.73 | −66 | +316 |
| Hughes | 13,455 | 1,093 | 3,545 | 2,658 | 7,131 | −6.44 | 887 | 2,905 | 1,891 | 7,205 | +4.29 | +10.73 | +11.03 | −0.30 | −9 | +256 |
| Haskell | 11,787 | 985 | 3,392 | 2,773 | 6,933 | −10.96 | 774 | 2,940 | 1,841 | 7,107 | +0.42 | +11.38 | +14.09 | −2.71 | −80 | +221 |
| Okfuskee | 11,451 | 1,067 | 2,945 | 2,267 | 6,061 | −1.17 | 910 | 2,615 | 1,713 | 6,219 | +7.25 | +8.43 | +9.86 | −1.43 | −37 | +212 |
| Noble | 10,899 | 1,240 | 3,814 | 1,469 | 6,755 | +10.76 | 1,276 | 3,580 | 1,269 | 7,058 | +17.66 | +6.90 | +3.77 | +3.13 | +112 | +314 |
| Washita | 10,884 | 841 | 3,575 | 1,739 | 6,745 | −2.26 | 787 | 2,975 | 1,190 | 6,789 | +8.93 | +11.18 | +8.25 | +2.93 | +87 | +311 |
| Pushmataha | 10,807 | 870 | 3,297 | 2,733 | 6,874 | −13.37 | 671 | 3,045 | 1,750 | 7,274 | −2.02 | +11.35 | +15.70 | −4.35 | −133 | +185 |
| Love | 10,780 | 703 | 2,742 | 2,254 | 6,548 | −8.78 | 703 | 2,494 | 1,541 | 6,881 | +5.79 | +14.58 | +12.03 | +2.55 | +64 | +287 |
| Johnston | 10,448 | 867 | 2,963 | 2,131 | 6,038 | −6.03 | 662 | 2,597 | 1,492 | 6,277 | +1.72 | +7.75 | +11.52 | −3.77 | −98 | +150 |
| Latimer | 9,645 | 960 | 3,064 | 2,637 | 6,079 | −12.05 | 716 | 2,466 | 1,805 | 6,212 | −0.02 | +12.03 | +14.32 | −2.30 | −57 | +198 |
| Nowata | 9,522 | 916 | 3,323 | 1,574 | 6,201 | +2.18 | 862 | 3,074 | 1,198 | 6,817 | +10.47 | +8.29 | +7.81 | +0.48 | +15 | +275 |
| Blaine | 8,515 | 886 | 2,980 | 1,257 | 5,371 | +6.33 | 866 | 2,580 | 1,058 | 5,635 | +14.79 | +8.46 | +4.63 | +3.83 | +99 | +251 |
| Woods | 8,443 | 804 | 2,702 | 893 | 4,957 | +11.74 | 833 | 2,505 | 734 | 5,078 | +18.80 | +7.06 | +3.56 | +3.50 | +88 | +235 |
| Kiowa | 8,181 | 764 | 2,461 | 1,648 | 4,902 | −2.57 | 744 | 2,239 | 1,194 | 4,911 | +8.92 | +11.49 | +9.31 | +2.18 | +49 | +241 |
| Major | 7,536 | 470 | 2,691 | 444 | 4,461 | +7.51 | 472 | 2,360 | 374 | 4,676 | +12.00 | +4.49 | +1.95 | +2.53 | +60 | +141 |
| Tillman | 6,780 | 565 | 1,850 | 1,355 | 3,996 | −3.37 | 507 | 1,607 | 1,049 | 4,033 | +5.54 | +8.91 | +7.90 | +1.01 | +16 | +131 |
| Alfalfa | 5,649 | 385 | 1,735 | 387 | 2,987 | +9.23 | 420 | 1,577 | 312 | 3,028 | +16.33 | +7.09 | +2.65 | +4.44 | +70 | +142 |
| Coal | 5,436 | 549 | 1,908 | 1,823 | 3,824 | −18.90 | 334 | 1,497 | 1,097 | 3,871 | −6.03 | +12.87 | +19.33 | −6.46 | −97 | +78 |
| Cotton | 5,432 | 545 | 1,843 | 1,108 | 3,788 | +0.32 | 418 | 1,534 | 755 | 3,819 | +7.48 | +7.16 | +9.48 | −2.32 | −36 | +111 |
| Jefferson | 5,431 | 444 | 1,613 | 1,074 | 3,495 | −3.20 | 346 | 1,406 | 745 | 3,558 | +3.67 | +6.87 | +9.79 | −2.92 | −41 | +82 |
| Greer | 5,373 | 394 | 1,342 | 1,057 | 2,925 | −6.78 | 383 | 1,304 | 683 | 2,930 | +6.06 | +12.84 | +12.83 | +0.01 | 0 | +136 |
| Beaver | 4,882 | 249 | 1,698 | 342 | 3,077 | +3.55 | 267 | 1,436 | 297 | 3,199 | +9.31 | +5.76 | +1.83 | +3.93 | +56 | +91 |
| Dewey | 4,207 | 321 | 1,767 | 528 | 3,068 | +0.96 | 307 | 1,425 | 396 | 3,057 | +8.59 | +7.63 | +4.26 | +3.38 | +48 | +112 |
| Grant | 4,067 | 375 | 1,599 | 452 | 2,913 | +7.94 | 403 | 1,413 | 354 | 2,922 | +16.41 | +8.47 | +3.40 | +5.07 | +72 | +144 |
| Ellis | 3,613 | 281 | 1,486 | 347 | 2,531 | +5.20 | 292 | 1,259 | 275 | 2,537 | +12.35 | +7.15 | +2.87 | +4.28 | +54 | +104 |
| Roger Mills | 3,259 | 191 | 1,320 | 609 | 2,382 | −11.10 | 235 | 1,100 | 409 | 2,380 | +4.18 | +15.28 | +8.38 | +6.89 | +76 | +128 |
| Harper | 3,172 | 317 | 1,168 | 283 | 1,944 | +12.58 | 258 | 1,034 | 226 | 1,911 | +13.13 | +0.54 | +2.73 | −2.19 | −23 | +30 |
| Harmon | 2,327 | 179 | 650 | 582 | 1,398 | −14.09 | 174 | 552 | 375 | 1,405 | +4.83 | +18.92 | +14.94 | +3.98 | +22 | +77 |
| Cimarron | 2,059 | 62 | 733 | 201 | 1,435 | −5.55 | 83 | 641 | 148 | 1,349 | +1.98 | +7.53 | +3.04 | +4.49 | +29 | +41 |

---
**Related:** [Home](Home) · [Locked Oklahoma Formula](Locked-Oklahoma-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
