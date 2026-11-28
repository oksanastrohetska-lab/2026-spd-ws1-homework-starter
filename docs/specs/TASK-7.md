<!-- owner: @oksanastrohetska-lab · why: Pin down TASK-7 behaviour before code so tests and review have a fixed target · review-by: 2027-04-23 -->

# Spec — TASK-7 Estimates in whole hours

- Ticket: [docs/tickets/TASK-7.md](../tickets/TASK-7.md)
- Drafted by: Claude Code (claude-sonnet-5-5)
- **Approval:** Approved by @oksanastrohetska-lab on 2026-11-28, before the code commit.

## Behaviour

`createTask` in `lib/tasks.ts` validates `estimateHours` when it is present:

- Accepted: a JavaScript `number` that is an integer with `1 <= n <= 40`.
- Rejected with `RuleViolation("estimateHours must be a whole number 1..40")`: `0`, `41`, `1.5`, `"3"`, `"abc"`,
  and also `NaN`, `Infinity`, negative numbers, booleans, objects and arrays (anything not an integer number in range).
- Absent (`undefined`) is allowed; the task is stored with `estimateHours: null`.
- Nothing is written to the database when the estimate is rejected.

`POST /api/tasks` needs no code change: it already maps `RuleViolation` to `422 {"error": "<message>"}` and a
created task to `201`.

### Decisions the ticket leaves open

1. `null` is treated like an omitted field (stored as `null`, 201). This is today's behaviour and avoids breaking
   clients that send `null`.
2. `1.0` and `2e1` are the same JSON numbers as `1` and `20`, so they are accepted.
3. The old message `estimateHours must be 1..40` is replaced, not kept alongside.

## Acceptance criteria

1. `1` and `40` are accepted; `0`, `41`, `1.5`, `"3"` and `"abc"` are rejected with the message above.
2. `POST /api/tasks` returns 422 for a rejected estimate and 201 for an accepted one.
3. A task without `estimateHours` is created with `estimateHours: null`.
4. Every case in (1) has a unit test in `lib/tasks.test.ts`.

## Test list (`lib/tasks.test.ts`)

| # | Input `estimateHours` | Expected |
|---|---|---|
| 1 | `1` | created, `estimateHours === 1` |
| 2 | `40` | created, `estimateHours === 40` |
| 3 | `0` | `RuleViolation` with the exact message |
| 4 | `41` | `RuleViolation` with the exact message |
| 5 | `1.5` | `RuleViolation` with the exact message |
| 6 | `"3"` | `RuleViolation` with the exact message |
| 7 | `"abc"` | `RuleViolation` with the exact message |
| 8 | omitted | created, `estimateHours === null` |
| 9 | any rejected value | `listTasks` is still empty (nothing stored) |

The 422/201 mapping (criterion 2) is existing route-handler behaviour; it is not unit-tested here and is listed in
the evidence file under "Not verified" unless run by hand.

## Non-goals

- No database migration; the column check stays as it is.
- No UI change.
- No change to titles or status transitions.
- No change to `app/api/tasks/route.ts`.
