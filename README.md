# Apprenticeship completion check

**Which apprentices did HR mark complete without a dated training record for every required module?**

This one-page Power BI report uses synthetic data for an independent Schaeffler case study. It covers HR completions from January 2025 through June 2026 in China, Germany, India and the USA. The four required modules are an assumption for this pilot.

[Download the Power BI project](global-apprenticeship-analytics.zip)

Extract the entire ZIP into a new folder. Open `Apprenticeship/Apprenticeship_Analytics.pbip` in Power BI Desktop and select **Home → Refresh**. Keep the report and semantic model folders beside the project file. Refresh loads the embedded snapshot without a database connection.

## What needs attention

HR marked **103 apprentices** complete. **71** have a completion date for all four modules on or before their HR end date. **32** need review. The report lists each apprentice once, even when several modules need checking.

| Reason for review | Apprentices | Suggested action |
| --- | ---: | --- |
| Missing date only | 26 | Ask the trainer to verify the completion date. |
| Missing record only | 4 | Ask HR to check the schedule and any approved exemption. |
| Both issues | 2 | Ask HR and the trainer to check both items together. |

## Try a case

Select **Germany** and **Electronics**. Of nine apprentices marked complete, seven have all four dates and two need review.

For **DE-029**, the Practical skills record has no completion date. HR recorded an end date of 2 May 2025, while Digital skills was scheduled for 22 May and has no record. The team should verify what happened before changing the HR status. A missing entry alone cannot establish that the apprentice missed training.

A next step would be to run this check before HR closes an apprenticeship and assign any unresolved cases to the local training team.

## How to verify the result

The sample schedules modules 45 days apart and stops creating training records at the HR end date. The SQL checks each apprentice against the four expected modules and groups the findings by apprentice ID. Power BI uses that ID to link the full list of completions to the review list. Both filters apply to the entire page.

The two source CSVs, SQL and a check script are in `Apprenticeship/source/`. To compare the SQL results with every row of the embedded snapshot, run `python source/check.py` from the extracted `Apprenticeship` folder with Python 3.9 or later. This check is optional.
