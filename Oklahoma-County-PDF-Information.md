# Oklahoma County PDF Information

> **\*2026 figures are marked UNOFFICIAL throughout this analysis.** They are the Oklahoma State Election Board's County Level Results export for the November 3, 2026 general election ([results.okelections.gov](https://results.okelections.us/OKER/?elecDate=20261103)), data last updated 11/06/2026, downloaded 11/19/2026. The Board's results site labels these "Official Results" (county election boards certified on Nov 6, 2026); they stay marked \* here by project rule. 2022 and 2024 figures are official Board results. Governor race unless a page says otherwise; denominator is total governor votes, all candidates (the Board does not publish county ballots cast). Registration: Board report vr2420, "Current Registration Statistics by County," as of Nov 1, 2022 and Nov 1, 2026. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

This 6-page summary covers all 77 Oklahoma counties, 2022 vs 2026\*, in the same layout as Nebraska's [93-County Summary PDF](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/93-County%E2%80%90summary%E2%80%90pdf). Counties are sorted by 2026 Democratic share of registration, highest first, with Oklahoma County first, and the last row of each table is the statewide total. Pages 1–3 give registration, Democratic governor votes and total governor votes with their changes; pages 4–6 give the Democratic share of governor votes and of registration. The residual and reverse-math results are on the [Reverse-Math](Reverse-Math) and [Floor-and-Ceiling](Floor-and-Ceiling) pages.

**[Download the 77-County Summary (PDF)](https://raw.githubusercontent.com/mbenson8989/Oklahoma-Election-Analysis/main/Oklahoma_77_County_Democratic_Registration_and_Vote_Change.pdf)** · [view on GitHub](https://github.com/mbenson8989/Oklahoma-Election-Analysis/blob/main/Oklahoma_77_County_Democratic_Registration_and_Vote_Change.pdf)

## Columns

**Table 1 (pages 1–3)**

| Column | Meaning |
|---|---|
| Dem Reg Share 2026 % | Democratic registered voters ÷ all registered voters, Nov 1, 2026 (the sort key) |
| Dem Reg 2022 / 2026 (Nov 1) | Registered Democrats, State Election Board vr2420 report, Nov 1 of each year |
| Reg Change # / % | 2026 minus 2022 registered Democrats; percent on the 2022 base |
| Dem Gov Votes 2022 / 2026\* | Votes for the Democratic governor candidate (Hofmeister 2022, Munson 2026\*) |
| Vote Change # / % (on 2022 base) | 2026\* minus 2022 Democratic governor votes; percent on the 2022 base |
| Total Gov Votes 2022 / 2026\* † | **Stands in for "Total Ballots."** Total governor votes, all candidates. Oklahoma does not publish county ballots cast, so no county ballot counts were estimated |
| Gov Votes Change # / % | 2026\* minus 2022 total governor votes; percent on the 2022 base |

**Table 2 (pages 4–6)**

| Column | Meaning |
|---|---|
| Dem Share of Gov Votes 2022 % / 2026\* % † | Democratic governor votes ÷ total governor votes (all candidates) |
| Change (pts) | 2026\* share minus 2022 share, in percentage points |
| Dem Share of Registration 2022 % / 2026 % | Registered Democrats ÷ all registered voters, Nov 1 |
| Total Registered 2022 / 2026 (Nov 1) | All registered voters (vr2420 Total column) |

† Total governor votes (OK does not publish county ballots cast). Statewide, the Board's published turnout percentage × Nov 1 registration gives 1,155,911 ballots cast in 2022 (the Board's published total) and 1,126,394\* in 2026; those appear only in the PDF's footnote, not in the county rows.

Row shading: blue = Democratic registration rose (Oklahoma, Canadian); orange = Democratic governor votes fell (43 counties).

## Verification

Every number in the PDF was checked against the raw Board files by a standalone script (`scripts/audit_pdf_cells_raw.py`) that reads the County Level Results CSV and XML exports and the vr2420 registration PDFs in `sources/` directly, recomputes each figure with exact fractions and half-up rounding at the displayed precision, and compares it with the PDF's text. 1,560 table cells, 8 statewide-row checks against the Board's grand totals and 7 text figures: **0 mismatches**. The cell-level log is [`verification/PDF_CELL_AUDIT.csv`](https://github.com/mbenson8989/Oklahoma-Election-Analysis/blob/main/verification/PDF_CELL_AUDIT.csv).

---
**Related:** [Home](Home) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) · [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs)
