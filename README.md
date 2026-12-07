# Marketing A/B Test: Does the Ad Campaign Increase Conversion?

An end-to-end A/B test analysis of a marketing campaign, comparing users who saw an **ad** with users who saw a **public service announcement (PSA)**.

## Summary

**Question:** Does showing the ad increase the conversion rate compared with showing a PSA?

**Result:** The ad group converted at **___%** versus **___%** for the PSA group, an absolute lift of **___ percentage points** (relative lift **___%**, 95% CI: ___ to ___, p = ___).

**Recommendation:** [Roll out the ad / Do not roll out / Keep testing], because [one or two sentences in plain language, including whether the lift is large enough to matter for the business].

## Dataset

- **Source:** Marketing A/B Testing dataset (Kaggle), file `marketing_AB.csv`
- **Size:** ~588,000 users
- **Columns:**

| Column | Description |
|---|---|
| `user id` | Unique user identifier |
| `test group` | `ad` (treatment) or `psa` (control) |
| `converted` | Whether the user purchased (0/1), the **primary metric** |
| `total ads` | Number of ads the user saw during the campaign |
| `most ads day` | Day of the week the user saw the most ads |
| `most ads hour` | Hour of the day the user saw the most ads |

## Experiment design

- **Control:** `psa`
- **Treatment:** `ad`
- **Primary metric:** conversion rate
- **Hypotheses:** H0: the conversion rate is the same in both groups. H1: it differs (two-sided).
- **Significance level:** alpha = 0.05
- **Target power:** 80%
- **Minimum effect of interest:** [X]% relative lift, because [short justification]

The hypotheses, metric, and decision rules were defined before looking at the results.

## Methodology

1. **Data quality checks:** missing values, duplicate rows, and duplicate user IDs.
2. **Sensitivity analysis:** the data was collected before this analysis, so I could not plan the sample size. Instead I calculated the smallest effect the sample could reliably detect at 80% power, and the sample size that would have been needed for a [X]% relative lift.


## Key findings

- [Finding 1: the main result in one sentence]
- [Finding 2: statistical vs. practical significance, i.e. whether the lift is large enough to matter]

## Limitations

- The assignment mechanism and intended split are not documented in the dataset.
- The balance variables were recorded during the campaign, so they cannot prove randomization.
- Only conversion was analyzed. Revenue per user and campaign cost are not in the data, so the business value of the lift cannot be calculated.
- With a sample this large, very small differences can be statistically significant, so practical significance matters as much as the p-value.


## Repository structure

```
.
├── README.md
├── requirements.txt
├── data/
│   └── marketing_AB.csv
└── marketing_ab_test.ipynb
```


If you keep the dataset in `data/`, update the path in the notebook's loading cell to `data/marketing_AB.csv`.

## Tools

Python, pandas, NumPy, SciPy, statsmodels, matplotlib, seaborn