# UAT-TIME-002 — Import OrangeHRM timesheets

@BABOK Related: UAT-TIME-002, UC-TIME-002, BR-TIME-002

| | |
|---|---|
| ID | UAT-TIME-002 |
| Status | Draft — not executed |
| Module | ksf_FA_Timesheets |
| Environment | FA 2.4.19 + ksf_FA_Timesheets, MySQL |

## Use Cases

- `ksf_FA_Timesheets/ProjectDcs/UC-TIME-002-import-orangehrm-timesheets.md`

## Test Cases

### UAT-TIME-002-001-convert

**Given** OrangeHRM submitted timesheets,
**When** imported,
**Then** hours become invoices with customer, project dimension 1 and activity/product mapping.

## Relationships

**Parent:** `ksf_FA_Timesheets/ProjectDcs/UC-TIME-002-import-orangehrm-timesheets.md`
**Requirements covered:** BR-TIME-002
**Tests:** _none_
