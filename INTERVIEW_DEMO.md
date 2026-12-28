# 10-minute interview demonstration

**Goal:** introduce one business problem, show three report pages, and explain one concrete next step. Do not spend the interview reading the source files or presenting seven dashboard tabs. Keep the relational model available for questions.

| Time | Show | Explain |
|---|---|---|
| 0:00–0:45 | Opening | "I prepared a small independent pilot of global apprenticeship reporting using synthetic training and HR data." |
| 0:45–2:00 | ERD / workflow | Four countries have inconsistent exports. Standardize codes, retain a quality audit, then use relational keys rather than one large spreadsheet. Python → normalized database → Power BI. |
| 2:00–4:30 | Global Overview | 360 accepted enrollments, 233 active, 82.8% of due modules completed, 92.7% weighted attendance. The reporting window is Jul 2024–Jun 2026; current status is at the snapshot. Select Germany and show 90 enrollments. |
| 4:30–7:00 | Training & Learning | Clear filters. 178 active outstanding due modules. Of 103 HR-marked completions, 71 have all required module completion records and 32 need review. Show one synthetic example from the register. Feedback is 4.0/5 with 68.9% response coverage; do not speak for nonresponders. |
| 7:00–9:00 | Data Quality & HR Migration | Global: 370 submissions = 360 accepted + 4 duplicates + 6 quarantined. USA migration: 90 on each side, 87 exact matches; 5 audit exception rows. Reconcile independently and resolve with data owners before cutover. |
| 9:00–10:00 | Closing | Propose a short cross-country KPI workshop to agree definitions, confirm the four-module rule with trainers, assign exception owners, and pilot shared reporting before scaling. |

If given eight minutes, shorten the workflow to 45 seconds and omit the feedback example. If given twelve minutes, add a live country/program filter demonstration and explain an ID mapping issue. Keep SQL, DAX and detailed checks as backup only.

## Five messages to remember
- Global comparability requires agreement on definitions; charts alone do not fix inconsistent data.
- Keep HR statuses authoritative until the discrepancy is verified.
- Focus the operational workload on active apprentices, not closed enrollments.
- Never confuse a source-row audit with unique people or a migration exception count with unique individuals.
- A pilot demonstrates a repeatable workflow; production adoption requires data stewardship, access control, source integration and stakeholder agreement.

## Honest scope
Synthetic records only. SQLite and the automated pipeline were tested; SQL Server is a deployment option, not a verified live implementation. The interview edition is a reduced presentation layer, not a smaller underlying data model. Describe your own work and the assistance used accurately. No claimed impact on actual Schaeffler operations.
