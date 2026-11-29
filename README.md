# HR Job-Change Intent Dashboard (Power BI)

A Power BI dashboard identifying which of 19,158 labeled candidates in a data-science training pool report intent to look for a new job, and what is associated with that intent.

![Dashboard overview](images/Dashboard_Overview.png)

## Summary

Built an HR analytics dashboard in Power BI to find which candidates were most likely to be looking for a new job, and what factors went with that intent. City development index, career stage (years of experience), and university enrollment status emerged as the strongest correlates. A composite risk-scoring layer segments the pool: stated intent was **54% in the high-risk group vs. 14% in the low-risk group**, a nearly 4x gap (measured on the same data the score was built from; see Limitations). A real data-quality defect was caught and fixed along the way, and the final deliverable is a one-page executive dashboard with KPIs and 6 visuals that a recruiting or L&D team can act on.

> **Note on framing:** the data records *stated intent to change jobs* among training enrollees. It is not actual employee turnover, so results describe intent, not attrition.

## Key Drivers

**Job-change intent by experience**

![Change rate by experience](images/change_rate_by_Experience.png)

**By employer type**

![Change rate by employer type](images/change_rate_by_city_employee_type.png)

**By city development index**

![Change rate by city development](images/change_rate_by_city_development.png)

**By city**

![Change rate by city](images/change_rate_by_city.png)

## Business Problem

Which candidates are most likely to report intent to change jobs, what factors are associated with that intent, and how should recruiting and development effort be prioritized across the pool?

**Who this helps:**
- **Talent Acquisition**: identify receptive candidate pools and prioritize outreach
- **Learning & Development**: check whether training reaches the right people
- **HR / People Analytics**: a starting point for retention analysis (see Limitations)
- **Leadership**: one trustworthy view instead of anecdote

## Dataset

- **Source:** Kaggle, *HR Analytics: Job Change of Data Scientists* (`aug_train.csv` labeled, `aug_test.csv` unlabeled)
- **Included in this repo:** the combined file `data/HR_Analytics_file.csv`
- **Grain:** one row = one candidate/enrollee
- **Size:** 21,287 total rows (19,158 with a confirmed labeled outcome; 2,129 unlabeled test rows excluded from the intent analysis)
- **Fields:** city + city development index, gender, education, experience, employer type/size, university enrollment status, training hours, recency of last job change, and outcome (job-seeking intent)

## Tools Used

`Power BI Desktop` `DAX` `Power Query (M)` `Python (data prep)` `Data Profiling` `Segment Analysis`

## Approach

1. Connected directly to the Power BI semantic model so every number is traceable to a measure
2. Profiled every categorical field and computed job-change rate by segment to find real drivers, not guesses
3. Found and fixed a data-quality defect: `company_size` band "10-49" had been silently auto-converted to the date "Oct-49" upstream, fixed via an added, auditable column rather than overwriting the source
4. Tested 4 specific hypotheses against outcome data (see below) instead of charting everything
5. Built a governed DAX measure layer (started at ~22 measures across 4 folders, trimmed to 7 final measures actually used in visuals)
6. Built a composite 0-100 Flight Risk Score from the strongest observed drivers and compared stated intent across score bands
7. Excluded 2,129 unlabeled rows at the **measure level** (not row deletion), since Power BI's Query Editor kept reverting row-level deletes on refresh
8. Designed a one-page dashboard: 5 KPI cards + 6 visuals, each mapped to a specific business question

## Data Cleaning Decisions

| Issue | Decision | Why |
|---|---|---|
| `company_size` "Oct-49" (Excel date corruption of "10-49") | Added a cleaned column, kept the original | Keeps the fix auditable |
| 2,129 unlabeled rows | Excluded via a base measure filter | Row-level deletes weren't durable due to a Query Editor sync issue |
| 65 blank `experience` values | Excluded from the experience chart only, kept everywhere else | No reliable field to impute from; fabricating a value would be worse than omitting one chart |
| "Not Specified" employer type (38.8% intent rate, the highest of any segment) | Kept as its own segment | The signal was real and informative, not noise |

## Hypotheses & Results

Each hypothesis was checked by comparing intent rates across segments (descriptive; no significance tests yet).

| Hypothesis | Result | Evidence |
|---|---|---|
| Candidates in less-developed cities are more likely to seek a job change | **Supported** (strongest driver) | 57.9% at low city-development-index vs. 13.6-16.8% at high |
| Less-experienced candidates are more likely to be job-seeking | **Supported** | 43.9% at 0-1 yrs vs. 15.3% at 20+ yrs |
| Full-time students are more likely to be job-seeking | **Supported** | 38.1% vs. 21.1% for no enrollment |
| More training hours reduce job-seeking intent | **Not supported** | Rate stays flat (~25-27%) across all training-hour buckets |

## Flight Risk Score: Validation

Candidates flagged **high-risk** reported intent to change jobs **54%** of the time, versus **14%** for those flagged low-risk, so the score separates the two groups.

**Caveat:** the score was built and checked on the same labeled data, so this gap is likely optimistic. It has not yet been tested on held-out data.

## Recommendations

- Use the score to prioritize outreach to receptive candidate pools instead of treating every candidate the same
- Focus extra support on candidates from less-developed cities and less-experienced candidates, where stated intent is highest
- Don't use training hours as a proxy for intent: the data shows no relationship
- Treat this dashboard as a fast, interpretable first step; a machine-learning model could follow once the business trusts this simpler version

## Limitations & Next Steps

- **Intent, not attrition:** the data captures stated intent among training enrollees, not actual turnover. Re-test on real attrition data before using the score for retention decisions.
- **In-sample validation:** validate the score on a train/test split.
- **No significance tests:** add chi-square tests for each driver.

## Repository Structure

```
Talent_Attrition_Intelligence/
├── README.md
├── dashboard/
│   └── HR_Analytics_Dashboard.pbix
├── data/
│   └── HR_Analytics_file.csv
├── docs/
│   └── HR_Analytics_Presentation.pptx
├── images/
│   ├── Dashboard_Overview.png
│   └── change_rate_by_*.png
└── scripts/
    └── 01_prepare_powerbi_data.py
```

Open the `.pbix` in Power BI Desktop to explore the dashboard; screenshots are in `images/`.
