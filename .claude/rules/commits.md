---
paths:
  - "**"
---

<!-- owner: @oksanastrohetska-lab · why: Let anyone walk from a commit to its ticket, evidence and the agent involved, and let CI check it · review-by: 2027-04-23 -->

# Commit trailers

Every commit of a traced change ends with trailers (last paragraph, one per line):

- `Refs: <KEY>` — always, e.g. `Refs: TASK-7`. The branch is `<KEY>-<slug>`, the PR title starts with `<KEY>`.
- `Assisted-by: <tool> (<model>)` — when an agent wrote or changed any part of the commit; omit for human-only commits.
- `Evidence: docs/evidence/<KEY>/<slice>.md` — the file with commands, outputs, exit codes and the SHA they ran on. Only on the commit that adds the evidence.

Example:

```text
Reject fractional estimates

estimateHours must be a whole number 1..40; the API answers 422 otherwise.

Refs: TASK-7
Assisted-by: Claude Code (claude-sonnet-5-5)
Evidence: docs/evidence/TASK-7/whole-hours.md
```

One-line form (git 2.32+): `git commit -m "Reject fractional estimates" --trailer "Refs: TASK-7" --trailer "Assisted-by: Claude Code (claude-sonnet-5-5)"`

Order of work: commit the code → run the checks → write the evidence with that SHA → commit the evidence. A later code commit makes the evidence stale; the CI trace gate (`.github/workflows/trace-gate.yml`) then fails.
