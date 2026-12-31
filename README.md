# Foundation stage | Training record review

**Independent case study | Synthetic data | 30 June 2026**

Can trainers catch missing evidence before HR closes a Foundation stage record? Four required modules represent only the first part of training. This pilot uses simulated records from four countries. It describes no actual Schaeffler results or procedures.

Open Foundation.svg for the database diagram.

[Download the interactive Power BI project](global-apprenticeship-analytics.zip?raw=1)

## Open the report

Extract the entire ZIP into a new folder. Open `Apprenticeship/Apprenticeship_Analytics.pbip` and choose Home → Refresh. Keep ReportingFolder set to Portable. Each query reads a built-in copy of its verified CSV as of 30 June 2026. No folder setup is needed in this mode.

For optional external CSV refresh, use Home → Transform data → Edit parameters. Set ReportingFolder to the full path of the extracted reporting folder without quotes or a trailing slash. Apply and refresh. To switch back, set it to Portable.

## Compare and investigate

Select two countries directly in Country. The cards combine them. On Overdue training records, the stacked columns separate countries within each age band. Select a module bar to narrow the follow-up count, rate, age chart and list. The base stays all active people in the chosen countries and programs. Each matching person retains their full list of gaps and oldest due date. Click the selected bar again to clear it. Selecting an age segment or a review reason filters the other chart and the list while keeping the summary cards in context.

## Two decisions

| Page | Synthetic result | Suggested action |
|---|---|---|
| Completion check | HR marked 103 complete. Dated records support 71. Review 32 (31.1%). | Verify missing dates with trainers. Ask HR to check schedules where the end date precedes a planned module. |
| Overdue training records | Of 233 active people, 96 have dates for every due module. Follow up with 137 (58.8%), including 106 over 180 days. | Start with the oldest outstanding evidence and review weekly with site trainers. |

## Model and measures

SQLite stores seven normalized tables. A site determines country. Each program requires four modules planned 45, 90, 135 and 180 days after the start. A left join keeps requirements even when records are absent. See **Foundation.svg** or **Foundation.mmd** inside the project.

Power BI imports 1,344 apprentice–module pairs and four dimensions for apprentice, site, program and module. Single-direction filters flow into the fact table. Country and program filters apply across both pages.

* **Review rate** counts distinct HR completions with any missing, undated or late evidence divided by all HR completions in scope.
* **Overdue rate** divides active people with at least one unresolved due record by active people. **Average days overdue** uses each affected person's earliest unresolved planned date once.
* **Confirmed modules** divides confirmed pairs by required pairs excluding future active modules. **Missing dates by module** counts existing undated records in scope. One person can have several.
* A gap prompts verification. It cannot establish missed training. The snapshot excludes withdrawals, has no live HR connection and cannot measure the effect of reminders.

Run `python source/check.py` from the extracted Apprenticeship folder with Python 3.10+ to rebuild SQLite and the CSV exports from the fixed source files. Only external mode reads updated exports. Portable mode always uses the included fixed snapshot. The script stops on unexpected snapshot results.
