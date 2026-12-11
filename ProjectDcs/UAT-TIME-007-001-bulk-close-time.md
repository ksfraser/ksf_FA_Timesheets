# UAT-TIME-007-001 — Admin bulk-closes time on event close

@BABOK Related: UAT-TIME-007-001, UC-TIME-007-001, BR-007, FR-TIME-007-002

| | |
|---|---|
| ID | UAT-TIME-007-001 |
| Status | Draft — not executed |
| Module | ksf_FA_Timesheets |
| Environment | FA 2.4.19 + ksf_FA_Timesheets, MySQL |

## Use Cases

- `ksf_FA_Timesheets/ProjectDcs/UC-TIME-007-001-admin-bulk-close-time.md`

## Test Cases

### UAT-TIME-007-001-001-bulk

**Given** a closed event with member attendees,
**When** an admin bulk-closes,
**Then** exactly one checked-member row per attendee is created in one transaction.

## Relationships

**Parent:** `ksf_FA_Timesheets/ProjectDcs/UC-TIME-007-001-admin-bulk-close-time.md`
**Requirements covered:** BR-007, FR-TIME-007-002
**Tests:** _none_
