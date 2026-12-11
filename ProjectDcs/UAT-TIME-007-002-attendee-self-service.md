# UAT-TIME-007-002 — Attendee self-service time entry

@BABOK Related: UAT-TIME-007-002, UC-TIME-007-002, BR-007, FR-TIME-007-003

| | |
|---|---|
| ID | UAT-TIME-007-002 |
| Status | Draft — not executed |
| Module | ksf_FA_Timesheets |
| Environment | FA 2.4.19 + ksf_FA_Timesheets, MySQL |

## Use Cases

- `ksf_FA_Timesheets/ProjectDcs/UC-TIME-007-002-attendee-self-service.md`

## Test Cases

### UAT-TIME-007-002-001-self

**Given** a closed event,
**When** a regular attendee logs their own time,
**Then** exactly one row is created for them with idempotency guard.

## Relationships

**Parent:** `ksf_FA_Timesheets/ProjectDcs/UC-TIME-007-002-attendee-self-service.md`
**Requirements covered:** BR-007, FR-TIME-007-003
**Tests:** _none_
