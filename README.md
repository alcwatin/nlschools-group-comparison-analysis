# NLSchools Language Achievement Analysis

An end-to-end exploratory and reporting project analyzing student language performance across 2,287 students from the `MASS::nlschools` dataset. This repository pairs an interactive Excel Executive Dashboard with a statistical R analysis to evaluate how class structure (multigrade vs. non-multigrade), socioeconomic status (SES), and baseline verbal IQ relate to language proficiency.

---

## Executive Summary & Key Findings

* Proficiency Gap (+11.0 pp): Non-multigrade classes achieve a 63.6% pass rate (language score >= 40) compared to 52.6% in multigrade classes.
* SES Gradient: Average language scores climb steadily across SES tiers in both cohorts:
  * Multigrade: Low SES 35.3 → Medium SES 40.4 → High SES 44.0 (Overall mean: 39.2)
  * Non-multigrade: Low SES 38.1 → Medium SES 42.6 → High SES 45.1 (Overall mean: 41.6)
* Baseline Check (Confounding Factors): Non-multigrade students also show slightly higher average verbal IQ (11.9 vs. 11.7) and a larger share of higher-SES students.
* Recommendation: Do not attribute the full 11.0 pp proficiency gap to class structure alone. Pair descriptive segmentation with controlled regression analysis (included in the R script) before reallocating resources across class types.

---

## Repository Contents

| File | Description |
`NLSchools_Executive_Summary.xlsx` - Interactive Excel workbook with cleaned raw data, linked PivotTables, slicers, and an executive dashboard.
`NLSchools_Analysis.Rmd` - R Markdown source file containing data exploration, regression controls, and narrative code.
`NLSchools_Analysis.pdf` -  Rendered report summarizing the statistical findings.

---

## Excel Workbook Structure (`NLSchools_Executive_Summary.xlsx`)

1. `Nlschool data` (Raw Data): Cleaned dataset of 2,287 records with feature-engineered columns for segmentation:
   * `Class_Type` (Multigrade vs. Non-multigrade)
   * `Class_Size_Cat` (Small: 10–19, Medium: 20–29, Large: 30–39)
   * `SES_Group` (Low, Medium, High SES)
   * `Proficiency_Flag` (Below `<40` vs. Pass `>=40`)
2. `Pivot Analysis`: Two interconnected PivotTables linked to a `Class_Size_Cat` slicer for dynamic filtering across class sizes.
3. **`Executive Summary`: Stakeholder-ready dashboard featuring:
   * Clustered Column Chart: Average Language Score & Verbal IQ by Class Type and SES.
   * 100% Stacked Bar Chart: Language Proficiency Rate (`>=40`) segmented by Class Type and SES tier.
   * Key Findings Note: Concise narrative and recommendation linking back to the R regression controls.

---

## Tools & Skills Demonstrated

* Microsoft Excel: Data hygiene, feature engineering, PivotTables, interactive slicers, data visualization, and executive reporting.
* R (`MASS`): Statistical analysis, cohort comparison, and regression-based confounding controls.
* Analytical Approach: Cohort segmentation, hypothesis testing, and translating raw metrics into actionable recommendations.

---

## Data Source

* `MASS::nlschools` — Eighth-grade pupils in the Netherlands (Venables & Ripley, *Modern Applied Statistics with S*).
