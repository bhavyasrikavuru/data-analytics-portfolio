Hill Country Snack Foods: Capital Structure Optimization & FP&A Scenario Model
=============================================================================

Executive Summary
-----------------
Ahead of CEO Howard Keener’s retirement, Hill Country Snack Foods faces a strategic capital allocation decision: whether to maintain its debt-free, cash-heavy balance sheet ($181.1M cash, $0 debt) or execute a leveraged share repurchase to optimize its cost of capital and shareholder returns.

Using dynamic pro forma financial modeling, downside recession stress testing, and peer benchmarking, this analysis recommends a 40% Debt-to-Capital recapitalization ($290.0M debt issuance + $55.0M excess cash deployment = $345.0M share buyback).

Key Analytical Takeaways
------------------------
- EPS Peak at 40% Leverage: Earnings Per Share increases by +14.9% from $2.88 (0% debt) to $3.31 (40% debt). Pushing leverage to 60% ($435.0M debt) erodes EPS to $3.10 due to higher borrowing costs (4.40% BBB rate jumping to a 7.70% B rate) and a 25% tender premium.
- Investment-Grade Credit Cushion: At 40% debt, Hill Country maintains an interest coverage ratio of 11.86x, comfortably above S&P's BBB benchmark (~4.1x), preserving financial flexibility and its 30% dividend payout policy.
- Recession Resilience: Under a severe downside stress test (-30% EBIT shock), interest coverage remains strong at 8.30x, avoiding liquidity distress during economic downturns.
- Peer ROE Competitiveness: Recapitalizing lifts Return on Equity (ROE) from 12.5% to 20.5%, outperforming Snyder's-Lance (4.6%) and narrowing the gap with PepsiCo (30.8%).


Pro Forma Scenario Summary (2011 Base)
--------------------------------------

| Metric | 0% Debt (Actual) | 20% Debt | 40% Debt (Recommended) | 60% Debt |
| :--- | :---: | :---: | :---: | :---: |
| New Debt Issued ($M) | $0.0 | $145.0 | $290.0 | $435.0 |
| Excess Cash Deployed ($M) | $0.0 | $55.0 | $55.0 | $55.0 |
| Total Stock Repurchase ($M) | $0.0 | $200.0 | $345.0 | $490.0 |
| Assumed S&P Bond Rating | AAA | AAA/AA | BBB | B |
| Annual Interest Rate | 0.00% | 2.85% | 4.40% | 7.70% |
| Ending Shares (Millions) | 33.88 | 29.71 | 26.98 | 24.48 |
| Net Income ($M) | $97.6 | $94.9 | $89.4 | $76.0 |
| Earnings Per Share (EPS) | $2.88 | $3.20 | $3.31 | $3.10 |
| Interest Coverage Ratio | N/A | 36.61x | 11.86x | 4.52x |


Visual Analysis
---------------

1. EPS Optimization Curve

![Pro Forma EPS Across Capital Structures](visuals/visualseps_vs_leverage.png.png)

2. Downside Recession Stress Test (40% Debt Target)

![Recession Stress Test Interest Coverage](visuals/visualsrecession_stress_test.png.png)

3. Peer ROE Benchmarking

![Peer ROE Comparison](visuals/visualspeer_roe_comparison.png.png)


Repository Structure
--------------------
01-Hill-Country-Capital-Structure/
├── data/
│   ├── historical_financials.csv
│   └── peer_benchmark.csv
├── model/
│   └── Hill_Country_Capital_Structure_Model.xlsx
├── visuals/
│   ├── eps_vs_leverage.png
│   ├── recession_stress_test.png
│   └── peer_roe_comparison.png
└── README.md


Modeling Standards & Methodology
--------------------------------
- Dynamic Architecture: Separation of raw assumptions (Inputs), scenario mechanics and stress testing (Pro_Forma_Model), and competitive positioning (Peer_Benchmark) with zero hardcoded formula drivers.
- Color Conventions: Blue font denotes manual inputs; black font denotes dynamic formulas.
- Tools Used: Microsoft Excel (Scenario Analysis, Sensitivity Modeling, Custom Number Formatting, Data Visualization).
