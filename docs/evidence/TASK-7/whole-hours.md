# Evidence — TASK-7 whole-hours

- Revision: `3b6742a9f27337e1b0395395cca288193be2c1a2` (`git rev-parse HEAD` before writing this file; code commit "Reject non-whole estimates")
- Ran: 2026-11-28 17:36 EET, Darwin 27.2.0 (macOS), Node v25.2.1
- Who ran it: Claude Code (claude-sonnet-5-5), driven by @oksanastrohetska-lab

## `npm test`

```text

> ws1-homework-starter@0.1.0 test
> vitest run


 RUN  v5.1.0 /Users/o.strohetska/IdeaProjects/2026-spd-ws1-homework-starter

(node:92989) ExperimentalWarning: SQLite is an experimental feature and might change at any time
(Use `node --trace-warnings ...` to show where the warning was created)

 Test Files  1 passed (1)
      Tests  12 passed (12)
   Start at  17:36:02
   Duration  214ms (tests 40%, import 29%, transform 19%, worker 12%)
```

Exit code: 0

## `npm run typecheck`

```text

> ws1-homework-starter@0.1.0 typecheck
> tsc --noEmit
```

Exit code: 0

## Not verified

- `npm run build` was not run.
- The `POST /api/tasks` 422/201 mapping was not exercised against a running app; the route is unchanged and maps
  `RuleViolation` to 422 as before.
