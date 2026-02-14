TITLE: Campaign Performance & Brand Lift Analysis

 Project Overview
This project analyzes multi-market digital campaign performance data to evaluate both conversion efficiency and incremental brand impact.

The objective was to:

- Engineer performance and brand lift metrics
- Merge disparate datasets using common keys
- Quantify incremental impact
- Identify cross-market and cross-channel efficiency differences
- Generate data-driven budget optimization insights

Datasets
1️⃣ Historic Campaign Data
Fields included:
- Campaign Name
- Market
- Channel
- Spend (USD)
- Reach
- Conversions

2️⃣ Brand Lift Study Results
Fields included:
- Campaign Name
- Market
- Channel
- Absolute Lift
- Statistical Significance

Only statistically significant lift results were retained for analysis.

 Data Processing & Transformation

Data Integration
- Datasets were merged using:
  - Campaign Name
  - Market
  - Channel
- Power Query was used for:
  - Data cleaning
  - Filtering significant results
  - Left joins to preserve all historic campaign records

Feature Engineering
The following derived metrics were calculated:
-Cost Per Acquisition (CPA): CPA = Spend / Conversions
-Lifted Users: Lifted Users = Reach × Absolute Lift
-Cost Per Lifted User (CPLU): CPLU = Spend / Lifted Users
NB:CPLU was used as the primary metric to measure incremental brand efficiency.

Analytical Approach

The analysis was structured in three layers:
 1️⃣ Conversion Efficiency Analysis
- Aggregated CPA by channel and market
- Identified relative performance efficiency

2️⃣ Incremental Brand Impact Analysis
- Filtered for statistically significant lift
- Aggregated CPLU by channel and market
- Compared incremental efficiency across dimensions

3️⃣ Cross-Metric Comparison
- Evaluated divergence between CPA and CPLU
- Identified channels optimized for demand capture vs. demand creation

Key Findings

Channel-Level Insights
- Search delivered the lowest CPA but no statistically significant brand lift.
- YouTube delivered the lowest CPLU across markets.
- Display underperformed on both CPA and CPLU.
- Social showed moderate efficiency across both objectives.

Market-Level Insights
- Germany and the UK delivered the lowest CPLU.
- Emerging markets showed higher incremental cost per lifted user.

Strategic Interpretation
The data indicates a structural divergence between performance efficiency and brand efficiency:

- Search functions as a demand capture channel.
- YouTube functions as a demand creation channel.
- Social plays a hybrid role.
- Display lacks efficiency across both dimensions.

This highlights the importance of objective-driven media allocation rather than single-metric optimization.

Visualization
The analysis includes:

- CPA by Channel
- CPLU by Channel
- CPLU by Market
