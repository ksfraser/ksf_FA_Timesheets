# UC-TIME-001 — Create and manage timesheets

@BABOK Related: UC-TIME-001, BR-TIME-001, FR-TIME-001-001, FR-TIME-001-002

Status: Draft — design only
Module: ksf_FA_Timesheets

## Summary
## Summary
An employee creates a timesheet for a period, adds time entries linked to
project/stage/activity, gets overtime and billing rules, and submits for
approval.

## Acceptance

### UC-TIME-001-001-create

**Given** an employee,
**When** they create a timesheet for a period and add entries with project/stage/activity,
**Then** the entry is created and `time_entry_added` fires.

### UC-TIME-001-002-overtime

**Given** entries over 40 regular hours,
**When** submitted,
**Then** overtime is auto-calculated at 1.5x.


## Relationships

**Parent:** `ksf_FA_Timesheets/ProjectDcs/BR-TIME-001-import-orangehrm-customer-projects-and-activity-codes-as-dim.md`
**Children:** _none_
**Requirements covered:** BR-TIME-001, FR-TIME-001-001, FR-TIME-001-002
**Tests:** UAT-TIME-001
