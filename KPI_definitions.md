# KPI definitions

Fixed synthetic snapshot: 30 June 2026. Metrics are descriptive. Country/program filter context follows the shared dimensions. Source quality is not filtered by program because rejected rows may not have a valid program. Undefined rates are blank.

| KPI | Numerator | Denominator / unit | Interpretation |
|---|---|---|---|
| Total enrollment | Accepted distinct enrollment rows | count | One enrollment per apprentice in pilot |
| Active, completed, withdrawn | Rows in each standardized HR-reported status | count | Mutually exclusive; sum equals enrollment |
| Completion among resolved | Completed enrollments | Completed + withdrawn | Active enrollments excluded, not all-cohort completion |
| Withdrawal among resolved | Withdrawn enrollments | Completed + withdrawn | Not a future retention rate |
| Missed scheduled hours | Scheduled hours − attended hours | hours | Not automatically absences; descriptive scheduled-hour gap |
| Attendance | Sum attended hours | Sum scheduled hours | Weighted; not average of per-apprentice percentages |
| Modules completed | Due modules with nonblank completion date | count | Due during enrolled period |
| Module completion | Completed due modules | All due modules | Open/late modules remain in denominator |
| Outstanding due modules | Due − completed modules | count | Due modules still incomplete; includes closed HR records |
| Active outstanding due modules | Incomplete due modules for Active HR records | count | Operational follow-up, excludes closed enrollments |
| Closed outstanding due modules | Incomplete due modules for Completed or Withdrawn HR records | count | Historical or data reconciliation review |
| Completion status exceptions | HR-completed enrollments lacking all four recorded module completions | count | Requires training/HR review, not automatic status change |
| Module-confirmed HR completion | HR completed minus completion status exceptions | count | Training records support the HR status under pilot rule; not a credential validation |
| Completion review rate | Completion status exceptions | HR completed | 32 / 103 = 31.1% |
| On-time completion | Due modules completed by due date | All due modules | Includes outstanding modules in denominator |
| Mean observed score | Sum nonblank scores | Count of recorded scores (0–100) | No missing=0 imputation |
| Score coverage | Assessment rows with recorded scores | All assessment rows for completed modules | Distinguishes low scores from missing records |
| Average satisfaction | Sum rating | Response count (1–5) | Response-only, possible nonresponse bias |
| Feedback response coverage | Recorded responses | Accepted enrollments | At most one response per apprentice |
| Nonresponders | Accepted enrollments − responses | count | No recorded response in pilot |
| Acceptance rate | Accepted raw HR rows | All raw HR rows | Includes duplicates and quarantine in source denominator |
| Migration match rate | Matched legacy/new attributes | Legacy baseline rows | USA only; 87/90 = 96.7% |
| Migration exceptions | Audit rows other than Matched | count | Five audit rows; not necessarily five people |

Quality exceptions are filtered copies of the input audit: nonaccepted rows only. Migration exceptions are filtered copies of the reconciliation audit: all outcomes except Matched. These two audit-only views have separate country relationships and do not feed enrollment KPIs. Completion exceptions are independently derived at HR-completed enrollment grain and filtered by site/program. Count measures show zero for empty sets; rates with no denominator are blank. Country and program slicers are synchronized across the five business pages (including Training Integrity); the intake Country filter is independent and HR Migration is USA-only. Chart clicks deliberately do not change other KPIs.

No active date slicer is applied across snapshot metrics; monthly attendance uses the event month directly. Cross-country comparisons should consider local program mix and cohort timing.
