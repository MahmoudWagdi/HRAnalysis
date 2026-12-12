# PeopleIQ | HR Analytics Dashboard

<p align="center">
  <img src="assets/infographics/peopleiq-overview.svg" alt="PeopleIQ 16:9 workflow diagram with six analytical stages, forward arrows and conceptual feedback loops" width="100%" />
</p>

**A self-contained Power BI portfolio project for workforce analytics, attrition analysis, compensation and performance, and illustrative predictive risk reporting.**

[![Project Data Download](https://img.shields.io/badge/Project%20Data-Download-2EA44F?logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1ppM6CED4EBD6DphCLQfShxKDkiKLozMv/view?usp=sharing)
![Power BI](https://img.shields.io/badge/Power%20BI-PBIP-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-34495E)
![Power Query](https://img.shields.io/badge/Power%20Query-M-217346)
![Data](https://img.shields.io/badge/Data-Synthetic-64748B)

[Open Power BI project](PeopleIQ_HR_Analytics.pbip) · [Google Drive Link](https://drive.google.com/file/d/1ppM6CED4EBD6DphCLQfShxKDkiKLozMv/view?usp=sharing) · [Download presentation](presentation/PeopleIQ_Animated.pptx) · [Arabic setup guide](docs/README_START_HERE_AR.md) · [Technical notes](docs/TECHNICAL_NOTES.md)

## Contents

[Overview](#overview) · [Analytical workflow](#analytical-workflow) · [Workforce snapshot](#workforce-snapshot) · [Dashboard pages](#dashboard-pages) · [Data and semantic model](#data-and-semantic-model) · [Predictive analytics](#predictive-analytics--demo-evaluation) · [Getting started](#getting-started) · [Repository structure](#repository-structure)

## Overview

PeopleIQ brings employee demographics, retention indicators, pay, satisfaction, and model evaluation into a four-page interactive report. It is designed to demonstrate how HR metrics can be defined, modeled, and communicated in Power BI.

The project uses synthetic data embedded directly in its Power Query definitions. No external CSV, database, Python environment, or credentials are required to refresh the existing report.

## Analytical workflow

| Stage | Implementation | Output |
| --- | --- | --- |
| 01 — Ingest | Decode and decompress the embedded CSV snapshots | Four source tables |
| 02 — Prepare | Set data types, generate age and tenure sort keys, retain the six leading features | Analysis-ready fields |
| 03 — Model | Connect Employees and RiskSummary to DimDepartment | Two one-to-many relationships |
| 04 — Calculate | Implement reusable DAX measures for workforce and risk KPIs | 66 measures |
| 05 — Visualize | Build report pages, slicers and navigation | Four report pages, 82 visual definitions |
| 06 — Interpret | Compare observed attrition and precomputed model performance | Workforce and model evaluation metrics |

## Workforce snapshot

| Employee records | Stayed | Left | Snapshot attrition share |
| :---: | :---: | :---: | :---: |
| **1,600** | **1,174** | **426** | **26.6%** |

Source: [demo snapshot manifest](docs/validation/DEMO_SNAPSHOT_MANIFEST.json). These are unfiltered demo reference values, not live company statistics. Attrition share is the proportion of records labeled as having left, not an annualized turnover rate.

## Dashboard pages

| Page | Business questions |
| --- | --- |
| **01 — Overview** | How large is the workforce? How is it distributed across employee groups? |
| **02 — Attrition** | How does observed attrition vary across groups, overtime, satisfaction and tenure? |
| **03 — Pay & Performance** | How do income, performance, satisfaction and other workforce indicators compare? |
| **04 — Predictive** | What do the precomputed risk segments, holdout metrics and feature importance suggest about model behavior? |

The report includes slicers, KPI cards, navigation buttons and chart interactions. Holdout results and feature importance are global snapshots, not recalculated for individual slicer selections.

## Data and semantic model

| Table | Embedded source rows | Purpose |
| --- | ---: | --- |
| Employees | 1,600 | Employee-level demographic, employment, compensation and attrition attributes |
| DimDepartment | 3 | Shared department dimension |
| RiskSummary | 9 | Aggregated department and risk-band summaries |
| FeatureImportance | 14 | Precomputed model feature importance; Power Query imports the top six by mean AUC decrease |

```mermaid
flowchart LR
    D["DimDepartment"] -->|"Department (1 to many)"| E["Employees"]
    D -->|"Department (1 to many)"| R["RiskSummary"]
    F["FeatureImportance (standalone)"]
```

- **Power Query (M):** decompress embedded CSV snapshots, promote headers, set column types, and create age/tenure sort keys.
- **DAX:** calculate employee counts, attrition share, overtime comparisons, income, satisfaction, tenure and risk summaries.
- **Power BI Project (PBIP):** separate report definitions (PBIR) and semantic model (BIM), stored as version-controlled files.
- **PowerPoint:** companion presentation for communicating the project.

### Example DAX

```dax
Employee Records = COUNTROWS(Employees)

Employees Left =
    COALESCE(
        CALCULATE(COUNTROWS(Employees), KEEPFILTERS(Employees[Attrition] = "Yes")),
        0
    )

Snapshot Attrition Share = DIVIDE([Employees Left], [Employee Records])
```

## Predictive analytics — demo evaluation

The supplied snapshot identifies a **Calibrated Random Forest** evaluated on a 400-record holdout set.

| Metric | Model | Baseline |
| --- | ---: | ---: |
| ROC-AUC | 0.6556 | 0.5000 |
| Average precision | 0.3940 | 0.2650 |
| Brier score (lower is better) | 0.1839 | 0.1948 |
| Precision at threshold 0.50 | 0.5294 | 0.0000 |
| Recall at threshold 0.50 | 0.0849 | 0.0000 |
| F1 at threshold 0.50 | 0.1463 | 0.0000 |

The snapshot shows better ranking performance than the supplied baseline, but recall at the 0.50 threshold is very low (8.49%). The report illustrates model evaluation and aggregated review groups; it does not train a model or perform live inference. Training code is not included in this repository.

> **Responsible use:** All data are synthetic. Associations are not causal findings. The predictive component is a demonstration only and must not be used for individual employment decisions.

## Getting started

**Requirement:** Power BI Desktop for Windows with support for PBIP and PBIR report definitions.

1. Clone the repository or download and extract the complete ZIP.

   ```bash
   git clone https://github.com/MahmoudWagdi/HRAnalysis.git
   cd HRAnalysis
   ```

2. Open `PeopleIQ_HR_Analytics.pbip` in Power BI Desktop. Keep the project, report and semantic-model folders together.
3. Select **Home → Refresh** to load the embedded snapshots.
4. Navigate to **Overview**, clear filters and compare the KPI values with the workforce snapshot above. As a further check, selecting Sales should return 539 employee records according to the original setup guide.
5. Explore the four report pages. Use **Ctrl + click** on navigation and clear-filter buttons in Desktop edit mode.
6. Optionally use **File → Save As** to export a PBIX file, or view the [companion PowerPoint](presentation/PeopleIQ_Animated.pptx).

If prompted, enable the relevant project/report-format options supported by your Desktop version. See [technical notes](docs/TECHNICAL_NOTES.md) for validation limitations.

## Repository structure

```text
HRAnalysis/
├── README.md
├── PeopleIQ_HR_Analytics.pbip
├── PeopleIQ_HR_Analytics.Report/         # Report pages, visuals and resources
├── PeopleIQ_HR_Analytics.SemanticModel/  # Data, relationships, measures
├── presentation/
│   └── PeopleIQ_Animated.pptx
├── assets/
│   ├── infographics/
│   │   └── peopleiq-overview.svg
│   └── themes/
│       └── PeopleIQ_Theme.json
└── docs/
    ├── README_START_HERE_AR.md
    ├── TECHNICAL_NOTES.md
    └── validation/
        ├── DEMO_SNAPSHOT_MANIFEST.json
        └── PBIP_STATIC_QA_RESULTS.json
```

## Validation and limitations

- The existing Rev9 notes document a sort-dependency fix: age and tenure sort keys were moved into Power Query.
- The [original static QA record](docs/validation/PBIP_STATIC_QA_RESULTS.json) is retained for traceability. Some counts differ from the checked-in report; it is not a fresh test result.
- Power BI Desktop execution, refresh, DAX evaluation, rendering and interaction testing still require Windows-side verification.
- No real employee data, live dashboard link or license is supplied here.

## Author

[Mahmoud Wagdy](https://github.com/MahmoudWagdi)
