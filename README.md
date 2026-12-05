# Do 90% prediction intervals hold for new concrete mixes?

Split conformal prediction promises that an interval contains the truth about 90% of the time, provided the calibration data and the new case are exchangeable. This notebook checks what happens when the new case is a concrete recipe the model has never seen.

## Data
Concrete Compressive Strength, I-Cheng Yeh, UCI Machine Learning Repository (id 165), CC BY 4.0, loaded from the OpenML copy (data id 4353). 1030 tests, 427 distinct recipes (identical values in all seven ingredients), no missing values, 25 exact duplicate rows. 181 recipes were tested more than once and they account for 784 rows.

## Method
Random forest, split conformal with absolute residual scores, target coverage 90%, about 60/20/20 train, calibration and test, 200 random splits for each scheme.

$$\hat q=s_{(\lceil (n+1)(1-\alpha)\rceil)},\qquad C(x)=[\hat f(x)-\hat q,\ \hat f(x)+\hat q]$$

## Results

| Split | Mean coverage | 5th to 95th percentile | Mean width (MPa) |
|---|---|---|---|
| A. Rows shuffled | 90.2% | 84.4 to 95.1% | 16.9 |
| B. New recipes in test, shuffled calibration | 82.6% | 74.2 to 91.3% | 16.4 |
| C. New recipes in test and in calibration | 89.9% | 80.9 to 97.6% | 21.6 |

![Coverage by split](figures/02_coverage_by_split.png)

In A, 70.6% of test rows had a row with the same recipe in training. In B the mean absolute error was 3.64 MPa on calibration rows and 4.64 MPa on the new recipes, so the interval was sized for an easier problem. Grouping the calibration set the same way as the test set brought average coverage back to the target, at the price of wider intervals.

Group results are weaker than the average. For measured strength above 46.1 MPa, coverage was 80.3% (A), 60.8% (B) and 73.7% (C).

![Coverage by group](figures/03_coverage_by_group.png)

## Limits
* No laboratory or batch identifier, so recipes from the same source can sit on both sides of a grouped split.
* Grouped splits are not exactly the setting of the row-level theorem. C is an empirical check.
* Near-identical recipes count as different recipes.
* One model family, one score and one coverage level.
* The 200 splits reuse the same 1030 rows.

## Files
`conformal_concrete.ipynb` holds the full analysis with outputs. `results_by_split.csv`, `results_summary.csv`, `coverage_by_age.csv` and `coverage_by_strength.csv` hold the numbers.
