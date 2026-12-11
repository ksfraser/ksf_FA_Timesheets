# UC-TIME-002 — Import OrangeHRM timesheets into FA for invoicing

@BABOK Related: UC-TIME-002, BR-TIME-002

Status: Draft — design only
Module: ksf_FA_Timesheets

## Summary
## Summary
Submitted OrangeHRM timesheets are imported into FA for invoicing: customer,
project (dimension 1) and activity code (dimension 2 or product), with billable
rates sourced from price sheets per customer.

## Acceptance

### UC-TIME-002-001-import

**Given** OrangeHRM submitted timesheets,
**When** imported,
**Then** hours convert to FA invoices with customer, project dimension and activity/product mapping.


## Relationships

**Parent:** `ksf_FA_Timesheets/ProjectDcs/BR-TIME-002-import-orangehrm-timesheets-into-fa-for-invoicing.md`
**Children:** _none_
**Requirements covered:** BR-TIME-002
**Tests:** UAT-TIME-002
