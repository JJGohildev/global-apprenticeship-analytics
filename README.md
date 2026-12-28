# Global Apprenticeship Analytics & Digital Reporting System

Independent candidate portfolio pilot for apprenticeship development and digital processes in a global manufacturing environment. **All data is synthetic; this project is not commissioned by or affiliated with Schaeffler.**

## Interview edition — three-page Power BI report

**[Download the compact interview project](global-apprenticeship-analytics-interview.zip)** (134 source files, including native PBIP, SQL, SQLite, Python, data, tests and documentation).

1. Extract the complete ZIP into a **new folder**.
2. Open `powerbi/Apprenticeship_Analytics.pbip` in Windows Power BI Desktop.
3. Refresh using the default Embedded mode; no SQL Server instance is needed.
4. Follow the [8–12 minute walkthrough](INTERVIEW_DEMO.md).

The new edition reduces the report to three pages while preserving the original validated dataset, model, 13 tables, 17 relationships and DAX measures. The [full seven-page V3 archive](global-apprenticeship-analytics-v3.zip) remains available as technical backup.

**Reporting window:** 1 July 2024–30 June 2026 (24 observed months); status snapshot as of 30 June 2026.

| Report page | Business question | Synthetic results |
|---|---|---|
| Global Overview | How is global training progressing? | 360 enrollments; 233 active; 82.8% module completion; 92.7% weighted attendance |
| Training & Learning | Where should teams follow up? | 178 active outstanding due modules; 103 HR completed; 71 module-confirmed; 32 review cases; rating 4.0/5 and response coverage 68.9% |
| Data Quality & HR Migration | Can we rely on the source data and migration? | 370 submitted, 360 accepted, four duplicates, six quarantined; USA: 90 legacy, 90 new, 87 exact matches; five exception audit rows |

## Architecture

Four local HR and training exports → Python standardization and validation → normalized relational database → shared reporting dimensions → DAX KPI measures and interactive Power BI reporting.

![Reporting model](reporting_model.png)

![Relational model](relational_model.png)

Country/program filters apply to the two business pages. The final page uses fixed global intake and USA-only migration scopes. Exceptions remain available for investigation instead of being silently deleted or corrected. The date range and snapshot are explicitly displayed; the single status snapshot is not presented as a historical headcount series.

## Documentation and verification

- [Interview walkthrough](INTERVIEW_DEMO.md)
- [Case study, full V3](case_study.md)
- [KPI definitions, full V3](KPI_definitions.md)
- [HR migration strategy](migration_strategy.md)
- [V3 historical Desktop verification](DESKTOP_VERIFICATION.md)
- [V3 historical release notes](POWER_BI_V3.md)

**18 automated checks passed for the compact edition.** The previous V3 report opened in Power BI Desktop; its Global Overview and Training Integrity headline values and Germany filter were verified from user-provided screenshots. The new three-page native layout requires fresh Windows Desktop testing. The included SQLite pipeline was executed; SQL Server deployment scripts are not verified on a live instance. No real employee data or claimed corporate business impact.

Python · SQL Server (deployment scripts) · SQLite · Power Query · Power BI · DAX · Git/GitHub
