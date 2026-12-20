# Marketing A/B Test Analysis

## Problem statement
A company showed ads to one group of users and a neutral public service announcement (PSA) to another group. Do the ads really increase conversions, or is the gap just luck? This project tests that with proper statistics and ends with a recommendation.

## Dataset
Marketing A/B Testing from Kaggle: https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing

588,101 users, one row per user. The data file is not in this repo, so download `marketing_AB.csv` from the link above and put it in the `data/` folder.

## How to run
1. Clone this repo and open the folder.
2. Create and activate a virtual environment, then install the libraries:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Put `marketing_AB.csv` in the `data/` folder.
4. Open `notebooks/ab_test_analysis.ipynb` and click Run All.

## Methods used
- Python, pandas, numpy for loading and checking the data
- Two-proportion z-test (statsmodels) with a chi-square test as a cross-check
- 95% confidence interval for the difference, plus a bootstrap check
- Relative lift
- Power analysis (statsmodels)
- Segment analysis by day of week and hour block (descriptive only)
- matplotlib and seaborn for charts

## Key results
- The ad group converted at 2.55% and the PSA group at 1.79%: a difference of 0.77 percentage points (95% CI: 0.60 to 0.94), a relative lift of about 43%.
- The z-test p-value is 1.7e-13, far below 0.05, so we reject H0: the gap is very unlikely to be just luck.
- That is about 769 extra conversions for every 100,000 users (range: about 595 to 943). The effect is real, but small in absolute terms.

![Conversion rate by group](images/conversion_by_group.png)

## Dashboard
A two-page Power BI dashboard presents the result. Page 1 shows the answer (conversion rates, difference with 95% CI, lift). Page 2 shows the segments and the limits, labelled as descriptive only. The p-value and power come from the Python notebook, not from Power BI.

![Dashboard page 1](images/dashboard_page1.png)
![Dashboard page 2](images/dashboard_page2.png)

PDF version: [dashboard/ab_test_dashboard.pdf](dashboard/ab_test_dashboard.pdf)

## Recommendation
Keep running the ad campaign, as long as the extra cost of ads over the PSA is lower than the value of the extra conversions. The data has no cost or revenue, so this must be checked. Full write-up: [reports/ab_test_report.md](reports/ab_test_report.md)

## Limitations
- The data has no information from before the experiment, so random assignment cannot be fully proven.
- The control is a PSA, not another ad, so this does not tell which ad design is best.
- The group split is 96% ads and 4% PSA by design, so a sample ratio mismatch check does not apply.
- Day and hour results are only descriptive. Each segment is small and many segments were checked, so one can look special by luck.
- `total_ads` is measured during the test, so its link with conversion is a pattern, not proof of cause.

![Lift by day](images/lift_by_day.png)

## Folder structure
```
.
├── data/          (put marketing_AB.csv here, not included)
├── images/        (charts, dashboard screenshots)
├── notebooks/     (ab_test_analysis.ipynb)
├── reports/       (ab_test_report.md)
├── README.md
├── requirements.txt
├── .gitignore
├── dashboard/     (PDF export; the .pbix file is kept local)
```