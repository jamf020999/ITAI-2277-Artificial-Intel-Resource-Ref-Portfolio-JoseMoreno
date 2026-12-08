# Phase 02 — Data Pipeline and Exploratory Analysis (Weeks 4–6)

**Course:** ITAI 2277 — Artificial Intelligence (AI) Resources & References  
**Project:** PinkMap  
**Team:** Phu, José, Mary, and Christian  
**Deliverable required by assignment:** Data report and preprocessed dataset  
**Phase due date:** September 29, 2026

## Overview

During Phase 02, the PinkMap team demonstrated an initial end-to-end workflow for preparing geographic and traffic-route information for analysis. The **Phase 02 presentation** describes a proof-of-concept dataset of **10 public Houston-area locations and 10 route observations**. A separately submitted early-prototype notebook embeds a larger collection of **530 public-location records**; it is a location dataset, not 530 traffic-route observations. The team used OpenStreetMap/Nominatim for place information and Mapbox Directions API for traffic-aware and typical route travel times.

The phase covers data acquisition, cleaning, feature engineering, chronological data splitting, exploratory analysis, and initial baseline comparisons. These figures describe the **Phase 02 milestone**, not the final project's larger dataset.

## My individual contribution — José Moreno

According to the **Phase 02 Project Journal**, I was responsible for **Week 5: Data Cleaning and Feature Engineering**. My documented work included:

- Assessing route data quality and excluding records without usable collection timestamps.
- Verifying that the 10 retained route rows did not duplicate origin–destination pairs.
- Standardizing route identifiers, measurement units, source information, and routing profiles.
- Retaining Route 1 with an **approximate-timestamp quality flag** instead of treating the timestamp as fully reliable.
- Engineering traffic-related fields:
  - `traffic_delay_seconds` — traffic-aware duration minus typical duration.
  - `traffic_status` — faster or slower than typical.
  - `day_of_week` and `time_period` — categories derived from collection time.
  - `rush_hour` — whether the time falls in the 7–9 AM or 4–6 PM windows.
  - `avg_speed_mph` — estimated average speed based on distance and duration.

This work helped transform route records into a more consistent dataset that teammates could analyze and use for baseline modeling.

## Team milestone highlights

| Stage | Evidence from submitted presentation and journal |
| --- | --- |
| Data acquisition | 10 public places and 10 timestamped route rows, using Nominatim and Mapbox |
| Cleaning and feature engineering | Standardized route fields, timestamp checks, traffic-delay features |
| Data transformation | Five-step workflow from raw records to quality-checked, model-ready data |
| Data splitting | Chronological 70% training / 10% validation / 20% testing split (7 / 1 / 2 rows) |
| Exploratory analysis | Average route distance 7.29 miles; average traffic time 15.46 minutes; 7 routes faster and 3 slower than typical |
| Initial modeling | Team compared a typical-duration baseline with a small linear model on a two-row test set |

**Important limitation:** The initial sample was very small, and its model metrics were preliminary. The team explicitly treated this milestone as a proof of concept rather than evidence of production-level prediction accuracy.

## Submitted work

- [`PinkMap_Group_4_Phase2_Team_Presentation.pptx`](Submitted-Work/PinkMap_Group_4_Phase2_Team_Presentation.pptx) — 14-slide presentation covering data sources, cleaning, engineered features, descriptive statistics, and preliminary model comparisons.
- [`PinkMap_Phase2_Project_Journal.docx`](Submitted-Work/PinkMap_Phase2_Project_Journal.docx) — Project journal documenting the contributions of Phu (data collection), José (cleaning and feature engineering), Mary (transformation and descriptive statistics), and Christian (patterns and baseline models).

- [`PinkMap_Prototype_Progress_Phase_2.ipynb`](Submitted-Work/PinkMap_Prototype_Progress_Phase_2.ipynb) — early prototype notebook with an embedded 530-place Houston location dataset, basic data-quality checks, location-category chart, Folium map, Mapbox driving-traffic request, route display, and average-speed calculation. **The GitHub-ready copy has its embedded Mapbox access token removed.** When run, it prompts for a token if one is not available in the `MAPBOX_TOKEN` environment variable.
- [`pinkmap_phase2_embedded_locations.csv`](Datasets/pinkmap_phase2_embedded_locations.csv) — a CSV extracted from the notebook's embedded 530-location dataset for easier inspection and reuse; **derived for this portfolio**, not a separately submitted original file.

**Scope note:** The presentation's 10-location/10-route milestone and the notebook's 530-location embedded dataset are different snapshots of the work. The notebook is an early technical prototype, not evidence that the complete application or trained AI model was finished in Phase 02. The original notebook upload is preserved separately; the public portfolio contains a token-sanitized copy.

## Skills demonstrated

Data cleaning · Data quality checks · Feature engineering · Python/Pandas · Data visualization with Matplotlib and Folium · Mapbox API integration · Timestamp handling · Dataset standardization · Team collaboration · Technical communication

## Useful resources

- [Mapbox Directions API](https://docs.mapbox.com/api/navigation/directions/)
- [OpenStreetMap](https://www.openstreetmap.org/)
- [Nominatim](https://nominatim.org/)

> **Attribution:** The presentation and journal are team deliverables. My documented individual contribution is the Week 5 cleaning and feature engineering section. Other work is credited to the respective team members.
