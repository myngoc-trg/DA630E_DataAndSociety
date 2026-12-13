# When Balancing Gets Expensive

**DA630E Data and Society, Assignment 2**

This project examines upward manual Frequency Restoration Reserve (mFRR) capacity prices in Sweden. Svenska kraftnät buys this capacity so the power system can increase production or reduce consumption when needed.

I compared extreme prices across SE1, SE2, SE3 and SE4, then included contracted volume to estimate monetary exposure.

The full report is [report/report.pdf](report/report.pdf). The analysis source is [report/report.tex](report/report.tex).

## Research question

Do extreme upward mFRR capacity prices occur at different rates across Sweden's bidding zones?

I also checked whether contracted volume changes which procurement hours deserve attention. Price alone is not enough: an expensive hour with little contracted capacity may cost less than a moderately priced hour with a large volume.

## Data

I used Svenska kraftnät's open [mFRR Capacity Market dataset](https://data.svk.se/dataset/mfrr_capacity_market).

The final sample covers January-November 2026 and contains 31,972 upward capacity records. For regional comparisons, I used 7,924 hours observed in all four zones.

The data is stored at [knime/analysis_flow/data/mfrr_capacity.csv](knime/analysis_flow/data/mfrr_capacity.csv).

## Method

An extreme price is above 60 EUR/MW, the empirical 95th percentile of the available prices. I compared:

- Extreme-price frequency between zones
- Estimated exposure above 60 EUR/MW: price excess multiplied by contracted volume
- Differences after accounting for month and clock-hour effects

The analysis uses paired hourly comparisons, Newey-West HAC standard errors, and Holm correction for six regional pairs per response.

The main KNIME workflow is [knime/analysis_flow.knwf](knime/analysis_flow.knwf). Its extracted workflow is in [knime/analysis_flow](knime/analysis_flow).

## Main result

SE4 had the highest extreme-price frequency:

| Zone | Extreme-price frequency |
|---|---:|
| SE1 | 2.47% |
| SE2 | 2.61% |
| SE3 | 3.29% |
| SE4 | 11.37% |

SE4 also had a clear frequency difference from the other zones. But frequency and monetary exposure did not give the same priority.

For SE4 compared with SE3, extreme-price frequency was 8.08 percentage points higher in SE4. The exposure difference was not significant in the main analysis. Mean exposure per extreme hour was EUR 18,688 in SE3 and EUR 7,119 in SE4.

This is the central finding: a zone can have more extreme-price hours but lower cost during those hours if it contracts less capacity.

Across all available records, 1,573 prices were above 60 EUR/MW. These records accounted for EUR 35.05 million of estimated capacity payments.

## Exposure ranking

Ranking records by price and by monetary exposure gave different priorities.

The top 320 records by exposure captured EUR 1.25 million more exposure than the top 320 records selected by price. The top 800 records by exposure, 2.5% of available records, accounted for 87.10% of total exposure.

The figures are in [report/pictures](report/pictures). The exposure decomposition is shown in [exposure_decomposition.png](report/pictures/exposure_decomposition.png).
