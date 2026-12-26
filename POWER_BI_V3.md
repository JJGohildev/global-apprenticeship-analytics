# Power BI V3 — accuracy and training integrity

## What changed
- Seven 16:9 native report pages, with consistent high-contrast headers, KPI cards, footers, and definitions for a nontechnical audience.
- Synchronized country and training-program slicers on five business pages; independent source-quality country filter; fixed USA migration scope.
- Chart clicks do not silently change other cards or denominators. Select the slicers for deliberate comparisons.
- Rates use the relevant populations, return blank for undefined denominators, and retain missing assessment scores as missing.
- Counts display zero when no rows qualify; rate comparison charts use a 0–100% range, score and rating charts use their natural full scales.
- Data Quality has an actionable duplicate/quarantine register; HR Migration has its own 5-row exception register and separate legacy/new reconciliation.
- Two audit-only filtered tables and one new completion exception fact. The synthetic sources and seed are unchanged; reporting views now expose module-level status and completion exceptions.

## Independent expected values (clear all business and quality filters)

| Page | Check | Expected |
|---|---|---:|
| Global Overview | Enrollments / active / completed / withdrawn | 360 / 233 / 103 / 24 |
| Global Overview | Completion among resolved (103 / 127) | 81.1% |
| Training Performance | Due / completed / outstanding | 1,381 / 1,144 / 237 |
| Training Performance | Active outstanding / closed outstanding | 178 / 59 |
| Training Integrity | HR marked complete / module-confirmed / exceptions | 103 / 71 / 32 |
| Training Integrity | Review share (32 / 103) | 31.1% |
| Training Performance | Completion / on-time rate | 82.8% / 33.5% |
| Training Performance | Mean observed score / coverage | 77.5 / 93.2% |
| Attendance & Retention | Attendance | 92.7% |
| Attendance & Retention | Scheduled minus attended hours | 40,212 |
| Attendance & Retention | Withdrawal among resolved | 18.9% |
| Learning Experience | Rating / recorded responses / response coverage | 4.0 / 248 / 68.9% |
| Learning Experience | Nonresponders | 112 |
| Data Quality | Submitted / accepted / duplicate / quarantined | 370 / 360 / 4 / 6 |
| Data Quality | Acceptance / register rows | 97.3% / 10 |
| Data Quality (Germany only) | Submitted / accepted / duplicate / quarantined | 94 / 90 / 1 / 3 |
| Data Quality (Germany only) | Acceptance / register rows | 95.7% / 4 |
| HR Migration | Legacy / new / exact matches | 90 / 90 / 87 |
| HR Migration | Exact match rate / exception register rows | 96.7% / 5 |

The five exceptions are one linked field mismatch, two unmatched legacy records, and two unmapped new records. They are audit rows, not necessarily unique people. Legacy and new records reconcile independently. A perfect run would need authority to resolve the mismatches; no fictional improvement to the source records has been asserted.

The companion `v3_acceptance_checks.json` contains independently recomputed values for all 25 country/program selections (including All) and all five source-quality country selections, not DAX engine outputs.

## Verification status
- V3: 17 automated tests passed; 13 model tables, 17 relationships, seven pages, 87 visuals. Source bytes, foreign keys, model references, bounds, interaction definitions and all 25 country/program calculation scopes were checked independently. The offline preview passed 28 country/page selection checks.
- Previous V2: all six default pages opened in Power BI Desktop and supplied screenshots matched independent calculations on 23 December 2026.
- V3 Desktop rendering, refresh, live synchronized filters and optional PBIX export are pending. SQL Server deployment was not executed against a live instance.
- V3 static and offline previews are generated from the same reporting data; they are not native Desktop captures.

## Review workflow
Four required pilot modules define the evidence check. Of 103 HR-reported completions, 71 have all four recorded completions. 32 have missing required records, incomplete due modules or both. Do not silently change HR statuses; obtain trainer/HR evidence and a steward decision. The 237 outstanding due modules comprise 178 active, 31 HR-completed and 28 withdrawn records. The last two groups are not active follow-up workload. US-089 and US-090 have no crosswalk entry, so their label is Unmatched legacy record, rather than a missing mapped new record.

## Presenting to the interview panel
Start with Global Overview, then Training Performance, then Training Integrity, Data Quality and HR Migration. Demonstrate Germany as an example (94 submitted, 90 accepted; only four rows require review), and explain why quarantined and duplicate rows must not count toward business KPIs. Show the USA migration register to explain how a field mismatch could affect reporting. End with the proposed rollout: agree the definitions, validate with local teams, resolve exceptions, and only then scale.
