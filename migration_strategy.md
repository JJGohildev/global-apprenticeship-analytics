# HR system migration: reconciliation before cutover

**Scope:** fictional USA site exports, same snapshot. Legacy is the authoritative baseline for this pilot. New data is compared, not promoted.

1. Extract stable old/new snapshots and preserve source files.
2. Build one-to-one ID crosswalk (assert uniqueness on both sides).
3. Join the new export to legacy via the crosswalk; compare site, program, start date, end date and status.
4. Flag unmapped new IDs, field mismatches, and unmatched legacy records. Separate an absent crosswalk entry from a mapping whose target is absent; the pilot has two legacy IDs without crosswalk entries.
5. Independently reconcile each side:
   - Legacy: 87 matched + 1 field mismatch + 2 without a linked new record = 90.
   - New: 87 matched + 1 field mismatch + 2 unmapped = 90.
6. Review five exception rows (one status discrepancy, two unmapped new records, two legacy records without linked new records). They may overlap in identity; no assumption is made without a verified mapping.
7. Agree resolution with local HR and training stewards; rerun validation. Freeze cutover until critical exceptions are resolved, then compare aggregate KPIs before and after.

**Controls:** keep immutable extracts, timestamp versions, validate bridge uniqueness, record reviewed mapping decisions, authorize cutover and maintain rollback plan. Real production requires secure access, retention, privacy review and integration testing.

The deterministic example deliberately leaves the new system unapproved. Good data governance means reporting uncertainty, not forcing a 100% success metric.
