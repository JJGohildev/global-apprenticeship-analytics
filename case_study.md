# Case study: reliable global apprenticeship reporting

**Problem.** Four local training teams export HR and learning data independently. Local naming, date conventions and apprenticeship statuses differ. An HR-system transition introduces new IDs, missing mappings and status discrepancies.

**Goal.** Give an apprenticeship development team a shared model and clear measures without requiring everyone to know SQL or data science.

**Approach.** (1) Inspect the input structures and profile every HR record. (2) Standardize local codes/dates using explicit mapping. (3) Reject invalid and conflicting records into a review trail; never silently alter unknown values. (4) Separate core operational entities from repeated attendance, module and assessment events. (5) Reconcile old and new HR snapshots by crosswalk; do not promote new records until exceptions are addressed. (6) Build seven pages of reporting on the shared model.

**Demonstration evidence.** 370 source records → 360 accepted enrollments, 4 duplicate and 6 quarantine decisions. 90 legacy and 90 new records → 87 exact field matches plus five audit exception rows. Reconciliation counts both sides separately. Of 103 HR-reported completions, 71 have all four required module completions recorded; 32 need review. The active outstanding module queue has 178 items. All figures come from generated data and an executed validation pipeline.

**Business action.** The central team can prioritize source-quality follow-up, ask local trainers about low module-completion or survey coverage, and approve migration only after data stewards resolve mapping/status exceptions. No savings or improved retention are claimed.

**Presentation approach.** Show the inconsistent inputs, trace a rejected record, walk through the model using a simple analogy, show country-filtered reporting, explain migration review, and conclude with production rollout.
