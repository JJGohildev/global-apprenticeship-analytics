# Global Apprenticeship Analytics — Completion Assurance

**A decision-support pilot for global Apprenticeship Development.** Independent interview case for the Schaeffler internship in Digital Processes & Data Science. All records are synthetic; this is not an official corporate report.

## Business problem

An HR system can mark an apprenticeship as complete while the training system has missing or incomplete required-module records. How can a global team locate discrepancies, identify the cause and assign follow-up before relying on completion statistics?

The pilot uses four fictional country cohorts and four fictional training programs, with 24 observed months of attendance (July 2024–June 2026) and a fixed HR/training snapshot on 30 June 2026.

| Key finding | Proposed action |
|---|---|
| 103 HR-reported completions; 71 supported by all four required module records; **32 review cases (31.1%)** | Verify exceptions with HR and training coordinators. |
| USA: 11 of 26 HR completions require review (42.3%) | Prioritize the highest review volume and share in this synthetic dataset. |
| 178 active outstanding due-module records | Follow up on training workload by module. |
| 370 submitted rows; 360 accepted, four duplicates, six quarantined | Correct source issues while retaining an audit trail. |
| USA migration: 90 old and 90 new records; 87 exact matches; five exception audit rows | Resolve mapping and field discrepancies before considering cutover. |

## Final project

**[Download the final Power BI project and complete source files](global-apprenticeship-analytics.zip)**

1. Download the ZIP, extract into a new folder.
2. Open `powerbi/Apprenticeship_Analytics.pbip` and refresh in Embedded mode.
3. Explore **Completion Assurance**, **Training Follow-up**, and **Data Readiness**.

Native report, semantic model, relational database and ERDs, synthetic datasets, reproducible Python/SQL, automated tests, interactive offline preview and 10-minute interview guide are all in the one archive. No SQL Server is needed for the default embedded demo.

**Technical approach:** country exports → validation and quarantine → normalized database → shared reporting dimensions → DAX and Power BI. 13 semantic-model tables, 17 relationships. Nineteen automated checks passed. The updated Desktop visual layout and refresh still require final manual verification. No actual Schaeffler records, live HR system connection, automatic status changes or measured real-world results.

Only the latest edition is maintained on the main branch; older releases remain recoverable in Git history.
