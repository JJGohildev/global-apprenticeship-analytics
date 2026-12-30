# Apprenticeship completion check

**Does the training record support each HR completion, and can trainers catch missing dates earlier?**

This independent Schaeffler case study uses synthetic data from China, Germany, India and the USA. The pilot assumes four required modules for each apprentice. A missing date prompts a check. It cannot establish that an apprentice missed training.

[Download the Power BI project](global-apprenticeship-analytics.zip)

Extract the **entire ZIP into a new folder**. Open `Apprenticeship/Apprenticeship_Analytics.pbip` in Power BI Desktop and select **Home → Refresh**. Keep the report and semantic model folders beside the project file. Refresh loads the embedded snapshot without a database connection. Use the tabs at the bottom to switch pages. Both pages share the Country and Program filters.

## Two checks for the same problem

| Report page | Who is included | Result | Suggested action |
| --- | --- | --- | --- |
| **Completion check** | 103 apprentices marked complete by HR from Jan 2025 to Jun 2026 | 71 have all four dates recorded by the HR end date. 32 need review. | HR and trainers verify missing entries, dates and any exemptions before changing a status. |
| **Early follow-up** | 233 apprentices still active on 30 Jun 2026 | 96 have dates for every module due so far. 137 need follow-up. | Trainers check the people with the most missing dates first, starting with the oldest due module for each person. |

The groups are separate. Each list has one row per apprentice. The 24 withdrawn enrollments in the original sample fall outside both checks.

## Try Germany and Electronics

1. On **Completion check**, select **Germany** and **Electronics**. Of nine HR completions, two need review. For **DE-029**, Practical skills has a blank completion date. HR recorded an end date of 2 May 2025, but Digital skills was scheduled for 22 May and has no record. Check the log and schedule with the local team.
2. Keep the filters and open **Early follow-up**. Twelve of 15 active apprentices have at least one missing date. **DE-001** has three. Check Safety & quality first because it was due earliest. The same row shows the two other modules.
3. Clear both filters. Across the four countries, 101 active apprentices have one missing date, 31 have two and five have three. The second chart assigns each person to their earliest unconfirmed module so nobody appears twice.

The proposed next step is a weekly review at one site. Trainers would check the evidence and HR would confirm exceptions before sign-off. To assess the pilot, track the share of new HR completions needing review each month.

## How to verify the result

SQL pairs each apprentice ID with the four expected modules and checks the training records. The synthetic schedule spaces modules 45 days apart and stops creating training records at HR closure. For active apprentices the query excludes modules due after 30 June 2026. A dated record confirms documentation only.

Power BI links one roster to two review lists by apprentice ID. The source CSVs, SQLite query and check script are in `Apprenticeship/source/`. To compare every row of the embedded snapshot with the SQL result, run `python source/check.py` from the extracted `Apprenticeship` folder with Python 3.9 or later. This check is optional.
