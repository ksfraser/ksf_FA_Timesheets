# MANTIS-IMPORT — Imported Mantis items for ksf_FA_Timesheets

**Repo:** `ksf_FA_Timesheets`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 2 total (2 active, 0 resolved historical) — Business Requirement 2

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Business Requirements

### Mantis #0001018 — [BReq] Import OrangeHRM Customer Projects and Activity Codes as Dimensions
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0001018 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=1018
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Have Project be Dimension 1
> 
> Have Activity Code be Dimension 2.
> 
> This will allow timesheets to become billable.


### Mantis #0001023 — [BReq] Import OrangeHRM Timesheets into FA for invoicing.
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0001023 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=1023
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> On a submitted timesheet, convert hours to invoices.
> 
> Customer will be customer.
> 
> Project be Dimension 1
> 
> Activity Code be Dimension 2.
> 
> Might need a table of billable rates. Alternatively, use Price Sheets per customer. 
> 
> Alternatively, Activity might become "product" in FA. Project still becomes a dimension, but maybe dim2.

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0001018](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=1018) | BR | [`BR-TIME-001-import-orangehrm-customer-projects-and-activity-codes-as-dim.md`](BR-TIME-001-import-orangehrm-customer-projects-and-activity-codes-as-dim.md) |
| [#0001023](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=1023) | BR | [`BR-TIME-002-import-orangehrm-timesheets-into-fa-for-invoicing.md`](BR-TIME-002-import-orangehrm-timesheets-into-fa-for-invoicing.md) |
