# BR-TIME-002 — Import OrangeHRM Timesheets into FA for invoicing.

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0001023
Status: Imported (new / open) — needs review
Module: ksf_FA_Timesheets

## Business Requirement

Import OrangeHRM Timesheets into FA for invoicing.

## Detail (from Mantis)

On a submitted timesheet, convert hours to invoices.



Customer will be customer.

Project be Dimension 1

Activity Code be Dimension 2.



Might need a table of billable rates. Alternatively, use Price Sheets per customer. 



Alternatively, Activity might become "product" in FA. Project still becomes a dimension, but maybe dim2.

## Relationships

**Tests:** UAT-TIME-002

**Use Cases:** `ksf_FA_Timesheets/ProjectDcs/UC-TIME-002-import-orangehrm-timesheets.md`

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** `ksf_FA_Timesheets/ProjectDcs/BR-TIME-001-import-orangehrm-customer-projects-and-activity-codes-as-dim.md` ([#0001018](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=1018))

## Source & traceability

- **Mantis:** [#0001023](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=1023) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-TIME-002-import-orangehrm-timesheets-into-fa-for-invoicing.md`
- **Original Mantis status:** new / open

## Acceptance

_To be defined when this archived requirement is promoted._
