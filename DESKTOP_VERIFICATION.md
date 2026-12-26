# Native Power BI Desktop verification — historical V2 and pending V3

**Review date: 23 December 2026.** The V2 project was opened on Windows Power BI Desktop. The portfolio owner supplied screenshots of all six report pages. This records the visible default, unfiltered views, not a claim that every interactive combination was tested in the native DAX engine.

| Page | Visible values checked against independent pipeline results | Outcome |
|---|---|---|
| Global Overview | 360 total, 233 active, 103 completed, 24 withdrawn; 90 per country | Matches |
| Training Performance | 1,381 due, 1,144 completed, 82.8% completion, 77.5 mean observed score; outstanding module counts sum to 237 | Matches |
| Attendance & Retention | 92.7% attendance, 40,212 missed scheduled hours, 18.9% withdrawal among resolved, 24 withdrawn | Matches |
| Learning Experience | 4.0/5 observed mean, 248 responses, 68.9% coverage, 112 nonresponders | Matches |
| Data Quality | 370 submitted, 360 accepted, 97.3% acceptance, 4 duplicate and 6 quarantined rows; 10-entry source review register | Matches |
| HR Migration | 90 legacy, 90 new, 87 exact matches, 96.7% legacy-side match rate; five displayed exception rows | Matches |

The DAX and database calculations are aligned at the default report scope. No actual employer or employee data is used. On the Data Quality page, “duplicates are excluded from the model” refers to the accepted business facts; the duplicate source audit rows intentionally remain available for review.

## V3 remaining checks
V3 contains an additional Training Integrity page, an active-only outstanding queue and corrected migration labels. 17 automated source checks have passed; the V3 native file has not yet been opened in Desktop. Recheck all seven pages against the build guide.
- Select Germany on the Global Overview: 90 total, 57 active, 26 completed, 7 withdrawn. Confirm that Program and Country sync across the five business pages.
- On Data Quality, independently select Germany: 94 submitted, 90 accepted, 95.7% acceptance, one duplicate, three quarantined. Confirm four review rows and that the USA migration page remains unchanged.
- Confirm successful native refresh in Embedded mode.
- Optionally save a PBIX copy in Desktop and keep the PBIP source for version control.
- Optional visual polish: some long category labels truncate, and the audit table columns do not fill all available space. This does not change calculation accuracy; the report source is preserved as the version that rendered.

Original user screenshots were reviewed privately. They are not included in this repository. Static images in the screenshots folder are clearly labeled original-design previews and must not be presented as native captures.

- Training Integrity: verify 103 HR completed, 71 module-confirmed, 32 exceptions and 31.1% review share; scroll all 32 rows. Training Performance active follow-up = 178.
