# Where Would the Michelin Guide Go Next?

> **Archive** — Analysis code from a team course project for *Data Mining for Technology Management* (CTM3027, Fall 2026).
> Kept as submitted; no longer maintained.

## About
This was a three-person team project. I was responsible for the data analysis — data collection
and preprocessing, feature engineering, clustering, predictive modelling, validation, and the
candidate map — and this repository contains that code. Other parts of the project, such as the
literature review and the final presentation, were done together with my teammates.

Using public restaurant data (Korea Tourism Organization TourAPI) and the 2026 MICHELIN Guide Seoul & Busan list:

- **RQ1.** Which menus does the Michelin Guide favour in Korea?
- **RQ2.** Can public restaurant information predict Michelin selection and point to likely candidates outside Seoul and Busan?

## Key results
- **RQ1:** Two Michelin-like menu clusters — course & set-meal, and pork & cold-noodle Korean.
- **RQ2:** Random forest performed best (AUC 0.815); trained on Seoul only, it identified Busan's Michelin restaurants (AUC 0.755).
- **Application:** 644 candidate restaurants among 11,243 outside Seoul and Busan.

## Contents
| # | Notebook | What it does |
|---|---|---|
| 00 | `00_setup` | Creates the folder structure and validates the raw files |
| 01 | `01_preprocess` | Merges TourAPI details with Michelin labels (13,332 restaurants) |
| 02 | `02_features` | Builds 39 features: category, menu families, description topics (NMF), operations |
| 03 | `03_eda` | Descriptive statistics |
| 04 | `04_rq1_menu_clustering` | RQ1: association rules, K-medoids, hierarchical clustering |
| 05 | `05_rq2_prediction` | RQ2: LASSO, PCA + logistic, decision tree, random forest |
| 06 | `06_rq2_validation_application` | Seoul → Busan validation; scoring, candidates, region ranking, map |

- `data/` — raw source data, team-reviewed lists, and intermediate files
- `outputs/` — result tables, figures, and an interactive candidate map (`outputs/maps/06_candidates.html`)

## Notes
- Run in Google Colab with the project folder on Google Drive. To re-run, change `BASE` in the first cell of each notebook and run them in order (00 → 06). All notebooks are saved with outputs.
- Re-running may shift some values in the third decimal place due to library versions.
- Data: TourAPI (KorService2) via the Public Data Portal, collected October 2026; MICHELIN Guide Seoul & Busan 2026 list (Ng, 2026, Kaggle).
