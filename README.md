# Austrian Banks Benchmark FY2025: Erste Group vs. RBI vs. BAWAG

A peer analysis of the three largest listed Vienna-based banking groups, built in Excel from their FY2025 results. It compares profitability, efficiency, asset quality, capital and growth, and adds a weighted scorecard and charts.

📂 File: [`Austrian_Banks_Benchmark_FY2025.xlsx`](Austrian_Banks_Benchmark_FY2025.xlsx)

---

## Key results (FY2025)

| KPI | Erste Group | RBI (excl. Russia) | BAWAG Group |
|---|---|---|---|
| Net profit | €3,510m | €1,443m | €860m |
| Return on (tangible) equity | 16.6% | 10.6%* | 26.9% |
| Cost/income ratio | 47.9% | 53.1% | 36.1% |
| NPL / NPE ratio | 2.4% | 1.7%* | 0.8% |
| CET1 ratio | 19.3% | 15.5% | 14.2% |
| Net interest margin | 2.41% | 2.28% | 3.29% |
| Customer loan growth | +6.4% | +6.1% | +11.5%** |
| **Scorecard rank** | **2** | **3** | **1** |

\* RBI reports ROE on total equity (not tangible) and an NPE ratio (a broader measure than NPL).
\** Mostly acquisitions; BAWAG's organic loan growth was +3%.

## Key findings

1. **BAWAG leads on profitability and efficiency.** Its lean, retail-focused model produces a 26.9% RoTCE and a 36% cost/income ratio.
2. **Erste has the strongest capital position.** Its CET1 rose to 19.3% to pre-fund the Erste Bank Polska acquisition, which cuts about 455bp on consolidation in Q1 2026. This is a temporary peak, not a permanent buffer.
3. **RBI showed the biggest improvement.** ROE rose from 7.3% to 10.6% and NPE fell from 2.1% to 1.7%. It still has the highest cost/income ratio, and Russia remains the key tail risk.
4. **Comparability is the real analyst job here.** The three banks define returns, NPLs and CET1 differently. These differences are documented in the `Definitions` tab and must be normalised before drawing conclusions.

## Workbook structure

| Sheet | Content |
|---|---|
| `Summary` | KPI table, scorecard rank and findings |
| `Data` | Raw FY2025 and FY2024 figures, each hardcoded in blue with its source in a cell comment |
| `Analysis` | 12 derived KPIs (ROA, loan-to-deposit, growth, year-on-year changes), peer averages and colour scales |
| `Scorecard` | Ranking per criterion (`RANK`) and a weighted score with **editable weights**. The leader is found with `INDEX/MATCH` |
| `Charts` | Bar charts for ROTE, cost/income ratio, NPL and CET1 |
| `Definitions` | KPI definitions and comparability caveats |

**Try it:** put 50% weight on CET1 (a conservative regulator's view) and the ranking changes. This shows how much the conclusion depends on the analyst's priorities.

## Skills demonstrated

Reading bank annual reports and investor releases · bank-specific KPIs (CET1, NPL/NPE, CIR, NIM, RoTE) · peer benchmarking · Excel (`RANK`, `SUMPRODUCT`, `INDEX/MATCH`, conditional formatting, charts) · documenting sources and caveats.

## Sources

- Erste Group: Results 2025 investor information (26 Feb 2026) and Annual Report 2025 – erstegroup.com
- Raiffeisen Bank International: Preliminary Results 2025 IR release (30 Jan 2026) – rbinternational.com
- BAWAG Group: FY2025 results release (11 Feb 2026) and Annual Report 2025 – bawaggroup.com

## Next steps

- Add 9M 2026 figures, including Erste after the Poland consolidation
- Add market data (P/TBV vs. RoTE regression) to see which bank looks cheap relative to its profitability
- Add country-level exposure for CEE risk

---
*Student portfolio project based on public company disclosures. Not investment advice.*
