# Phase 04 — Application Development, Integration, Testing, and Deployment Preparation (Weeks 11–13)

**Course:** ITAI 2277 — Artificial Intelligence (AI) Resources & References  
**Project:** PinkMap — Houston traffic-aware route explorer  
**Team:** Phu Nguyen, José Moreno, Mary Nyando Balemba, Christian Mpabuka  
**Milestone:** Phase 04 progress update and presentation-ready prototype

## Overview

Phase 04 focused on turning the earlier PinkMap data and AI experiments into a user-facing navigation prototype. The six-slide group presentation describes work in **Week 11 (application development)**, **Week 12 (system integration and testing)**, and **Week 13 (deployment preparation)**, followed by a planned live demonstration and next steps.

The presentation describes **518 searchable Houston places**, **driving and walking route exploration**, **traffic-aware route comparisons**, an **experimental AI travel-time estimate panel**, **frequently searched destination suggestions**, and **route history**. These are claims in the submitted presentation; the slide deck alone does not establish that every feature was independently tested or available in the public deployment.

## My contribution — José Moreno

I was a member of the four-person PinkMap team throughout this phase. The submitted Phase 04 presentation **does not identify which member individually implemented or presented each feature**, so this portfolio does not assign specific programming, testing, or deployment tasks to me without supporting evidence.

My documented contributions in earlier phases include data cleaning, feature engineering, data-quality assessment, leakage prevention, and chronological data splitting. Those earlier responsibilities helped establish the data preparation and evaluation foundation for the application described here. Specific Phase 04 individual responsibilities can be added if a team journal, commit history, or other attribution evidence is supplied.

## Team work documented by week

| Week | Focus | Features and activities described in the slides |
| --- | --- | --- |
| **11 — Application development** | Build the interactive prototype | Searchable origin/destination inputs, driving/walking switch, fastest and least-congested route cards, Mapbox Directions and browser geolocation, AI estimate panel, frequent-destination suggestions, route-history repeat/export/clear actions |
| **12 — Integration and testing** | Connect the user workflow | Search UI → routing → AI estimate → history → route cards/map; unit, integration, and end-to-end checks described; search usability improvements; testing of mode switching and route rendering |
| **13 — Deployment preparation** | Package for demonstration | GitHub repository and GitHub Pages demo setup, Mapbox configuration, documentation and testing-package references, demonstration plan, and identified future improvements |

## Phase 04 technical scope and limitations

- **Location dataset:** The slides report **518 searchable Houston locations** in the application demo. This count describes locations, not traffic training observations.
- **Routing:** The presentation identifies **Mapbox Directions** for route options and geolocation for location-aware interaction. Driving and walking modes are described separately.
- **Experimental AI:** An estimate panel and frequent-destination suggestion feature are described. The presentation does **not** establish production-grade predictive accuracy or independent validation across unfamiliar routes.
- **Traffic collection:** The slides claim that **50 fixed routes are automatically collected every two hours**. This is recorded as a *presentation claim*, not a verified operational result. Earlier inspected historical data contained **15 distinct measured routes**, while a 50-route expansion had been configured or prepared; successful ongoing execution of all 50 is not established by this deck alone.
- **Testing:** The deck describes unit, integration, and system tests, but does not supply a standalone test log, coverage report, or reproducible test run as part of this Phase 04 submission.
- **Storage:** The slides explicitly state that a **persistent database layer remains a future enhancement**. Route history is a prototype feature and should not be described as server-backed permanent storage without further evidence.
- **Deployment:** A GitHub Pages web demo and deployment documentation are referenced. The slide deck alone does not verify present-day uptime or that the hosted app includes every locally demonstrated feature.

## Demonstration plan from the submitted presentation

1. Choose origin and destination from the searchable Houston places, or use GPS when available.
2. Compare driving route options and traffic-related labels.
3. Switch to walking mode and inspect pedestrian routing.
4. Display experimental AI estimates and frequent-destination suggestions.
5. Open route history to repeat or export saved searches.

## Submitted work

- [`PinkMap_Phase4_Weeks11-13_Presentation.pptx`](Submitted-Work/PinkMap_Phase4_Weeks11-13_Presentation.pptx) — original six-slide Phase 04 group presentation, renamed for consistency in the portfolio. Its slides cover the Week 11–13 milestones, app workflow, live-demo plan, and next improvements.

**Submission scope:** This Phase 04 folder currently includes the supplied presentation only. The slides mention application code, collection scripts, model training files, tests, and deployment documentation, but those files are **not included as Phase 04 submitted artifacts** in this folder. They may be added later after confirming which versions belong to this milestone.

## Skills demonstrated by the team

Frontend prototyping · User-interface design · Mapbox API integration · Geolocation · Route visualization · Machine-learning feature integration · Workflow testing · Debugging · GitHub Pages deployment preparation · Technical documentation · Product demonstration · Team collaboration

## Next improvements identified by the team

Persistent database storage; broader AI evaluation; more robust deployment and token management; accessibility and UI refinements; and additional user feedback.

> **Attribution:** Phase 04 is documented here as a team accomplishment. Specific individual implementation claims are intentionally withheld until supported by a project journal, commit history, or other direct evidence.
