# Technical notes and validation

## Project structure

The PBIP entry point references the sibling report directory. The report's `definition.pbir` uses a relative path to the sibling semantic model. These three project components remain in their original locations. The registered report theme remains inside the report's StaticResources directory; the separate reusable theme is under assets/themes.

## Data lineage

The four imported tables decode GZip-compressed, Base64-encoded CSV snapshots in Power Query. The manifest records their source row counts, SHA-256 hashes and model metrics. FeatureImportance sorts the 14 source rows by mean AUC decrease and imports six. The manifest's historical data_project_relative_path is provenance metadata, not a refresh dependency in the checked-in Power Query partitions.

DimDepartment relates to Employees and RiskSummary by Department. FeatureImportance is standalone. RiskSummary contains aggregated precomputed scores; holdout metrics are literal DAX constants in the semantic model.

## Static review of the checked-in project

The project definition contains four pages at 1600 × 900, 82 visual definition files (21 Overview, 21 Attrition, 20 Pay & Performance, 20 Predictive), four tables, two relationships and 66 measures (60 Employees, five RiskSummary and one FeatureImportance).

The preserved PBIP_STATIC_QA_RESULTS.json records 94 visuals across its four pages. That historical count does not match the current report tree. Do not interpret its static pass status as a new validation of this revision. Source snapshot numbers and hashes are recorded in the manifest; they were not independently recomputed in this documentation update.

## Desktop verification checklist

- [ ] Open the PBIP in Power BI Desktop and complete Refresh without errors.
- [ ] Clear filters on Overview: compare 1,600 records, 1,174 stayed, 426 left and 26.6% attrition share against the manifest.
- [ ] Select Sales and compare against the 539-record reference in the original setup guide.
- [ ] Test navigation, clear filters, slicers and visual interactions.
- [ ] Check AgeBand and TenureBand sort order and confirm no circular dependency errors.
- [ ] Check page layout, labels, tooltips and KPI rendering at Fit to page and Actual size.
- [ ] Confirm global holdout metrics and feature importance remain fixed while applicable risk summaries respond to department filters.

The original Rev9 QA record and Arabic setup guide are preserved verbatim. Desktop execution, rendering and model evaluation have not been tested as part of this repository organization update.

## Predictive limitations

The repository contains precomputed model outputs, not a reproducible training pipeline. The holdout metrics describe a synthetic demo and are not evidence of suitability for real HR decisions. In particular, recall at the 0.50 threshold is only 8.49%. Use this project for learning and portfolio demonstration only.
