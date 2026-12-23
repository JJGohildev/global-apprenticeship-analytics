# Global Apprenticeship Analytics & Digital Reporting System

An independent portfolio project demonstrating how an international manufacturing organization can standardize apprenticeship data, design a relational database, reconcile an HR-system migration and deliver reliable business intelligence.

**All records and outcomes are synthetic.** The project is not affiliated with or commissioned by Schaeffler, and no real employee information is used.

## Download the complete project

**[Download the full source package](global-apprenticeship-analytics-final.zip)** — includes 172 files with original folder structure: editable Power BI Project (PBIP), SQL, Python scripts, SQLite database, sample data, data dictionary, reproducible tests, and setup documentation.

1. Extract the ZIP to a new folder.
2. Open `powerbi/Apprenticeship_Analytics.pbip` in Windows Power BI Desktop.
3. Refresh using the default Embedded data mode. No SQL Server is required for the initial report.
4. Explore six report pages, including Data Quality and HR Migration.

## Business problem

Four training locations (Germany, India, China, USA) send different HR exports. Unstandardized codes, duplicate records and missing data make performance comparisons unreliable. A planned HR-system migration introduces changed identifiers and inconsistent fields. This pilot creates a validated, relational source of truth and a business-friendly reporting layer.

## Results — synthetic snapshot, 30 June 2026

| KPI | Result |
|---|---:|
| Accepted / submitted source records | 360 / 370 |
| Data acceptance rate | 97.3% |
| Active / completed / withdrawn | 233 / 103 / 24 |
| Completed due modules | 1,144 / 1,381 (82.8%) |
| Weighted attendance | 92.7% |
| Mean observed assessment score | 77.5 / 100 |
| Feedback response coverage | 68.9% |
| USA legacy / new HR records | 90 / 90 |
| HR migration exact matches | 87 (96.7%) |
| Migration exception audit rows | 5 |

Five migration exception rows are not necessarily five unique people. Legacy and new records reconcile independently. Metrics reflect the simulated dataset, not actual employer performance.

## Solution

Raw HR and learning exports → Python cleaning, mapping and quarantine → normalized relational SQL model → shared reporting dimensions → DAX KPI measures and six-page Power BI report.

![Relational model](relational_model.png)

![Reporting model](reporting_model.png)

## Report pages

- Global Overview: enrollment, status and country/program comparisons
- Training Performance: completion, timeliness, outstanding modules and score coverage
- Attendance & Retention: weighted attendance and resolved-enrollment outcomes
- Learning Experience: feedback rating and response coverage
- Data Quality: accepted, duplicate and quarantined records with exception register
- HR Migration: USA pilot, matching rate and reconciliation register

## Documentation and verification

- [Case study](case_study.md)
- [KPI definitions](KPI_definitions.md)
- [HR migration strategy](migration_strategy.md)
- [Power BI Desktop verification](DESKTOP_VERIFICATION.md)

**15 automated checks passed.** Default views of all six Power BI pages were visually verified in Windows Power BI Desktop on 23 December 2026; visible results matched independent calculations. Live slicer/refresh verification and SQL Server execution remain to be confirmed. The full source package includes reproducible Python generators, SQL scripts, SQLite data, native report definitions and a clearly labeled original-design browser preview.

## Technology

Python · SQL Server (deployment scripts) · SQLite (tested local database) · Power Query · Power BI · DAX · Git/GitHub

The downloadable archive preserves the complete source layout; the repository landing page highlights the case study, diagrams and validation evidence.
