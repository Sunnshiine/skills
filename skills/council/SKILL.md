---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before auditing, address outstanding PR comments, fix known issues, and run
checks (skip fixes to code being replaced).

Run three read-only delegates in parallel (the latest Claude Opus, Fable, and
Sonnet at high reasoning effort, or whichever models the user names). All three
models come from one vendor and can share blind spots, so give each delegate a
different angle: user-facing behavior and visuals, correctness and
regressions, or scope and simplicity.

For code reviews or `council N`, ask each delegate for a score out of 10. Tell
them to flag low-value or redundant tests and not deduct points for missing
permanent tests on narrow fixes or UI polish when proof is provided.

## Running rounds

- Verify each delegate's findings against the code as results arrive, but do
  not edit files until all delegates finish the round.
- Fix real bugs and run fresh rounds until every delegate hits `N/10` (or is
  satisfied), for at most 3 rounds unless the user asks for more. Stop early if
  a round returns only nits. If the cap ends the loop, report what is still
  open. The cap is not approval.
- Fight scope creep: never add tests or helpers just to chase nits or higher
  scores. If the PR size starts to grow meaningfully from review changes, stop
  immediately and check with the user.

## Reporting

Report all results in the thread. If a PR is open, edit the PR description (do
not post a comment), putting this table under the `## Evidence` section of the
`pr` skill's template:

```markdown
**Council review.** Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| Claude Fable | 8/10 | 10/10 |
| Claude Sonnet | 7/10 | 9/10 |
```

Write `no score` if a delegate omits one; never invent a score.
