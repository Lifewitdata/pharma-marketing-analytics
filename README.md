<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&pause=1000&color=2A7F62&center=true&vCenter=true&width=780&lines=Pharmaceutical+Marketing+Analytics;Which+campaigns+actually+drive+HCP+response%3F;Data+QA+%E2%86%92+EDA+%E2%86%92+KPIs+%E2%86%92+ML+%E2%86%92+Segmentation" alt="Typing SVG" />

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458?logo=pandas&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-classification-red)
![Statsmodels](https://img.shields.io/badge/Statsmodels-inference-8A2BE2)
![Plotly](https://img.shields.io/badge/Plotly-interactive%20viz-3F4F75?logo=plotly&logoColor=white)

**A 100% Python commercial-analytics pipeline for an international pharma marketing team — from dirty raw extracts to a customer-response model and a behavioral segmentation.**

</div>

---

## Why this project exists

International pharma marketing teams run campaigns across dozens of countries, channels, and HCP segments at once, and the honest question is always the same one a commercial lead asks in a budget review: **where is the spend actually working?**

This project answers it end to end, using only Pandas, NumPy, Matplotlib/Seaborn/Altair/Plotly, SciPy, Statsmodels, and Scikit-learn/XGBoost — no SQL, no BI tool, no Excel. Everything lives in one notebook with one logical step per cell.

## Pipeline

```mermaid
flowchart LR
    A[Synthetic Data<br/>4 datasets, 175K+ rows] --> B[Inject Realistic Dirt<br/>dupes · nulls · bad dates · orphan keys]
    B --> C[Data Quality Pipeline<br/>profile → clean → validate → document]
    C --> D[Last-Touch Attribution<br/>sale ↔ campaign linking]
    D --> E[EDA<br/>campaign · channel · market · product]
    E --> F[KPI Framework<br/>10 reusable metric functions]
    F --> G[Response Model<br/>LogReg · RF · XGBoost]
    F --> H[Behavioral Segmentation<br/>K-Means + PCA]
    style A fill:#2a7f62,color:#fff
    style C fill:#c96f4a,color:#fff
    style G fill:#4C78A8,color:#fff
    style H fill:#4C78A8,color:#fff
```

## The datasets

| Dataset | Rows (clean) | What it captures |
|---|---:|---|
| `customer_data` | 9,027 | HCP master records — country, specialty, segment, experience |
| `campaign_data` | 480 | Campaign type, channel, spend, target segment, dates |
| `engagement_data` | 98,918 | Customer × campaign touches — opens, visits, webinars, rep contact |
| `sales_data` | 63,547 | Product sales, units, revenue |

Raw extracts are deliberately dirtied first (duplicate loads, missing fields, invalid date ranges, orphaned foreign keys, inconsistent affiliate formatting) so the data-quality section is solving real problems, not going through the motions.

<details>
<summary><b>What the QA pipeline actually caught</b></summary>

- 8 campaigns with an end date recorded before the start date → swapped
- 987 orphaned engagement rows referencing a customer or campaign that doesn't exist → dropped
- 658 sales rows with non-positive units, 329 with negative revenue → dropped
- Country/specialty/channel/product values standardized across inconsistent affiliate formatting (`'AUSTRALIA  '` → `Australia`)
- Remaining nulls closed with median (numeric) or an explicit `Unknown` category (categorical), never silently guessed away

</details>

## What the data says

**Attribution.** Sales are linked to campaigns with last-touch, same-product attribution — 45.6% of sales have no qualifying prior touch and are labeled organic, so paid channels aren't credited for demand they didn't create.

**Channel economics diverge from channel attention.**

| Channel | Engagement rate | ROI |
|---|---:|---:|
| Sales Rep Visit | 87.8% (highest) | — |
| Email | — | 35.2x (highest) |
| Direct Mail | 60.7% (lowest) | — |
| Conference | — | 5.8x (lowest) |

The channel that gets the most attention (Sales Rep Visit) is not the channel with the best return (Email). A budget review built on engagement alone would misallocate spend.

**Statistical check.** A one-way ANOVA confirms engagement differs across channels well beyond chance (F=3406.2, p<0.001) — the gaps above are real, not sampling noise.

## Predicting the next responder

Framed as binary classification: will a given customer-campaign exposure produce meaningful engagement (top 30% of engagement scores), using only information known *before* the campaign runs.

| Model | ROC-AUC | Precision (responder) | Recall (responder) |
|---|---:|---:|---:|
| Logistic Regression | 0.714 | 0.65 | 0.45 |
| Random Forest | 0.713 | 0.67 | 0.40 |
| XGBoost | 0.711 | 0.65 | 0.44 |

All three land within a point of each other on AUC — a sign the ceiling here is the feature set, not the algorithm. A `statsmodels` logistic regression is fit alongside the tree models to get signed, interpretable odds ratios rather than only feature-importance scores.

## Behavioral segmentation

The commercial `customer_segment` label is a designation, not a behavior. K-Means on six engagement/response/revenue features (chosen by elbow + silhouette across k=2–8, settling on k=4) surfaces who customers actually are:

```mermaid
pie showData
    title Customer base by behavioral segment
    "High-Value, Low-Engagement" : 28.6
    "Growth Opportunity" : 29.0
    "Low-Value, Low-Engagement" : 25.0
    "High-Value, Highly Engaged" : 17.5
```

The **High-Value, Low-Engagement** slice (28.6% of the base) is the one worth a second look — customers buying at a healthy rate while barely engaging with campaigns, which usually means the current channel mix isn't why they're converting and a different lever (or none) is what's actually driving them.

## Stack

`pandas` · `numpy` · `matplotlib` / `seaborn` / `altair` / `plotly` · `scipy` · `statsmodels` · `scikit-learn` · `xgboost`

## Structure

```
pharma-marketing-analytics/
├── pharma_marketing_analytics.ipynb   # full analysis, one logical step per cell
├── data/
│   ├── customer_data.csv, campaign_data.csv, engagement_data.csv, sales_data.csv
│   └── raw/                           # dirtied extracts, pre-QA
└── README.md
```

## Run it

```bash
git clone https://github.com/Lifewitdata/pharma-marketing-analytics.git
cd pharma-marketing-analytics
pip install pandas numpy matplotlib seaborn altair plotly scipy statsmodels scikit-learn xgboost
jupyter notebook pharma_marketing_analytics.ipynb
```

---

<div align="center">
<sub>Part of a broader analytics portfolio — <a href="https://github.com/Lifewitdata">github.com/Lifewitdata</a></sub>
</div>
