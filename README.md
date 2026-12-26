# Global Apprenticeship Analytics & Digital Reporting System

An independent portfolio project demonstrating how an international manufacturing organization can standardize apprenticeship data, design a relational database, reconcile an HR-system migration and deliver reliable business intelligence.

**All records and outcomes are synthetic.** The project is not affiliated with or commissioned by Schaeffler, and no real employee information is used.

## Download the complete project

**[Download the full source package](global-apprenticeship-analytics-v3.zip)** — includes 190 files with original folder structure: editable Power BI Project (PBIP), SQL, Python scripts, SQLite database, sample data, data dictionary, reproducible tests, and setup documentation.

1. Extract the ZIP to a new folder.
2. Open `powerbi/Apprenticeship_Analytics.pbip` in Windows Power BI Desktop.
3. Refresh using the default Embedded data mode. No SQL Server is required for the initial report.
4. Explore seven report pages, including the new Training Integrity register.

## Business problem

Four training locations (Germany, India, China, USA) send different HR exports. Unstandardized codes, duplicate records and missing data make performance comparisons unreliable. A planned HR-system migration introduces changed identifiers and inconsistent fields. This pilot creates a validated, relational source of truth and a business-friendly reporting layer.

## Results — synthetic snapshot, 30 June 2026

| KPI | Result |
|---|---:|
| Accepted / submitted source records | 360 / 370 |
| Data acceptance rate | 97.3% |
| HR status: active / completed / withdrawn | 233 / 103 / 24 |
| Completed due modules | 1,144 / 1,381 (82.8%) |
| Active outstanding due modules | 178 |
| Module-confirmed HR completions | 71 of 103 |
| Completion status review exceptions | 32 (31.1%) |
| Weighted attendance | 92.7% |
| Mean observed assessment score | 77.5 / 100 |
| Feedback response coverage | 68.9% |
| USA legacy / new HR records | 90 / 90 |
| HR migration exact matches | 87 (96.7%) |
| Migration exception audit rows | 5 |

Five migration exception rows are not necessarily five unique people. Legacy and new records reconcile independently. Metrics reflect the simulated dataset, not actual employer performance.

## Solution

Raw HR and learning exports → Python cleaning, mapping and quarantine → normalized relational SQL model → shared reporting dimensions → DAX KPI measures and seven-page Power BI report.

![Relational model](relational_model.png)

![Reporting model](reporting_model.png)

## Report pages

- Global Overview: enrollment, status and country/program comparisons
- Training Performance: completion, timeliness, active apprentice follow-up and score coverage
- Attendance & Retention: weighted attendance and resolved-enrollment outcomes
- Learning Experience: feedback rating and response coverage
- Data Quality: accepted, duplicate and quarantined records with exception register
- Training Integrity: check HR completion against all four required module records; review exceptions without changing the source status
- HR Migration: USA pilot, matching rate and reconciliation register

## Documentation and verification

- [Case study](case_study.md)
- [KPI definitions](KPI_definitions.md)
- [HR migration strategy](migration_strategy.md)
- [V3 release notes and checks](POWER_BI_V3.md)
- [Power BI Desktop verification](DESKTOP_VERIFICATION.md)

**17 automated checks passed for V3.** All six default views of the earlier V2 report were visually reviewed in Windows Power BI Desktop on 23 December 2026. V3 native rendering, refresh, live slicer behavior and actual SQL Server deployment still require verification. The complete package includes reproducible Python generators, SQL scripts, SQLite, native Power BI definitions and an updated seven-page browser preview.

The 32 training-integrity exceptions are deliberate review flags, not automatic corrections to HR status. The previous V2 package remains available as a historical version.

## Technology

Python · SQL Server (deployment scripts) · SQLite (tested local database) · Power Query · Power BI · DAX · Git/GitHub

The downloadable archive preserves the complete source layout; the repository landing page highlights the case study, diagrams and validation evidence.
