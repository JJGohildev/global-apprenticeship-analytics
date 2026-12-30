# Apprenticeship completion check

**Which apprentices has HR marked complete without a dated record for every required module?**

In this independent Schaeffler case study, HR reports **103** completions. Training records support **71**. The other **32 people (31.1%)** need a check before the team uses the completion figures. All data is synthetic.

[Download the Power BI project](global-apprenticeship-analytics.zip)

Extract the entire ZIP into a new folder. Open `Apprenticeship/Apprenticeship_Analytics.pbip` in Power BI Desktop and select **Home → Refresh**. Keep the report and semantic model folders beside the project file. The sample is embedded, so the report works offline.

## Two views, one decision

| View | What it shows |
| --- | --- |
| **Overview** | HR completions and the subset needing review, by quarter and country. Country and program filters carry across both pages. |
| **Case review** | People by reason, gaps by module and a list of the records to check with HR or a trainer. |

The pilot covers HR end dates from January 2025 to June 2026 in China, Germany, India and the USA. The snapshot is dated 30 June 2026. Each quarter groups people by their HR end date. In April–June 2026, 11 of 21 completions needed review. The data cannot tell us when these gaps were resolved.

## One case to try

Select **Germany** and **Electronics**, then open **Case review**. Two people have three module gaps. Look at **DE-029**.

| Module | What happened | Who follows up |
| --- | --- | --- |
| Practical skills | A record exists, but its completion date is blank. | The trainer checks the attendance or assessment log for evidence. |
| Digital skills | HR closed the apprenticeship on 2 May 2025. The module was scheduled for 22 May, and the sample contains no record. | HR and the trainer check the schedule and any approved exemption. |

A gap triggers a review. The report leaves the HR status unchanged. In a live pilot, a site coordinator would assign each case to an owner, record the evidence and track the time to resolution. A check before HR closure could prevent the same issue recurring.

## How the check works

The four-module rule belongs to this pilot. Each required module must have a completion date on or before the HR end date. The sample schedule spaces modules 45 days apart and stops generating records at HR closure. All six absent rows concern a module scheduled after closure.

The SQL pairs 103 people with four requirements and compares those 412 expected records with 406 training rows. It finds **375 dated records, 31 blank dates and 6 absent rows**. Five people have two gaps each, so **37 gaps affect 32 people**. Counting those rows as people would inflate the review rate.

Power BI links one row per person in `Completions` to the corresponding module gaps in `Findings`. The two source CSVs, SQLite query and verification script are in `source/`. To reproduce the check from the extracted `Apprenticeship` folder, run `python source/check.py` with Python 3.9 or later. It compares every SQL result row with the embedded snapshot. Power BI refresh reloads that snapshot.
