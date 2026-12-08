# Phase 03 — Working AI Model (Weeks 7–10)

**Course:** ITAI 2277 — Artificial Intelligence (AI) Resources & References  
**Project:** PinkMap — Houston traffic-aware navigation prototype  
**Team:** Phu Nguyen, José Moreno, Mary Nyando Balemba, Christian Mpabuka  
**Assignment deliverable:** Trained model with evaluation report  
**Phase due date:** October 27, 2026

## Overview

During Phase 03, our team presented an experimental model for predicting **traffic delay in seconds** (traffic-aware duration minus typical duration) on 15 predefined Houston trips. The Phase 03 presentation documents model design, preprocessing, training and validation, Random Forest tuning, held-out testing, error analysis, and a demonstration of the then-current PinkMap web app.

The reported dataset snapshot contains **1,455 Mapbox-estimated route observations** collected between **October 7 and October 26, 2026**. These are API travel-time estimates, **not GPS-measured travel times**. The numbers in this README refer specifically to the Phase 03 snapshot, not later project versions.

## My individual contribution — José Moreno

According to slides **4–6** of the team presentation, my assigned presentation section focused on:

1. **Data quality assessment:** Explaining the 1,455-row dataset, 15 fixed routes, time coverage, and checks for missing, invalid, and duplicate records. The Phase 03 snapshot required no rows to be removed by those checks.
2. **Feature engineering and leakage control:** Identifying usable predictors (distance, typical travel time, cyclic hour, weekday, weekend/rush-hour indicators, and categorical route ID). Explaining why traffic duration, measured delay, derived status, and traffic-derived speed must **not** be used as prediction inputs because they reveal or depend on the target.
3. **Chronological splitting:** Explaining how **97 inferred collection runs** were kept intact and split into **67 training runs / 9 validation runs / 21 testing runs**. These correspond to **1,005 training / 135 validation / 315 testing observations**. Keeping later observations separate helps avoid evaluating the model on data from its training period.

These are the responsibilities documented for me in the submitted slides. Model tuning, final test interpretation, and app demonstration were assigned to other team members, and are credited as team accomplishments below.

## Team results documented in the presentation

| Item | Phase 03 result |
| --- | --- |
| Prediction target | Traffic delay = traffic-aware seconds − typical seconds |
| Candidate approaches | Zero-delay baseline, linear regression, Random Forest |
| Selected model | Random Forest with 100 trees, maximum depth 4, minimum 8 samples per leaf |
| Validation MAE of selected model | 44.93 seconds |
| Held-out test observations | 315 later records |
| Zero-delay baseline test MAE | 55.08 seconds |
| Selected Random Forest test MAE | 48.53 seconds |
| Relative test MAE improvement | Approximately 11.9% compared with zero-delay baseline |
| Test RMSE | 80.79 seconds (baseline); 74.08 seconds (forest) |
| Error analysis | Rush-hour MAE approximately 108.97 seconds versus 38.45 seconds at other hours |

**Interpretation:** These figures describe agreement with Mapbox-estimated traffic delays on a limited set of familiar routes. They **do not** demonstrate that customers saved 11.9% of their travel time or that the model generalizes to unseen routes. The Phase 03 presentation explicitly states that the trained notebook model was **not yet integrated into the live application** at this milestone.

## Submitted files

- [`PinkMap_Phase3_Final_Group4.pptx`](Submitted-Work/PinkMap_Phase3_Final_Group4.pptx) — the original 12-slide group presentation, renamed for a cleaner portfolio filename. Includes speaker notes identifying presenter responsibilities, model-design details, metrics, and limitations.
- [`Repository_and_Live_Demo_Links.txt`](Submitted-Work/Repository_and_Live_Demo_Links.txt) — the original text file submitted with links to the group repository and demo. Its demo URL contains a stray space after `https:`; a normalized clickable link appears below.

**Submission scope:** Only the presentation and links document have been supplied for Phase 03 so far. The presentation references a companion notebook (`PinkMap_Phase3_Live_Demo.ipynb`), a historical CSV, and model experiments, but **those files have not been provided as Phase 03 submissions**. They are not represented here as uploaded deliverables. They can be added later if available.

## Project links

- [Group PinkMap GitHub repository](https://github.com/phunguyenm/PinkMap)
- [Original group live demo](https://phunguyenm.github.io/PinkMap/PinkMap_App.html)

These are links supplied in the Phase 03 submission; availability and current behavior have not been independently verified for this portfolio.

## Skills demonstrated

Data validation · Feature engineering · Data leakage prevention · Time-based train/validation/test splitting · Machine-learning evaluation · Python and data-pipeline concepts · Model interpretation · Technical presentation · Collaborative software development

> **Attribution:** This was a team milestone. My documented contribution is the data quality, feature selection/leakage control, and chronological splitting section (slides 4–6). Other modeling and application results are presented as work by the team.
