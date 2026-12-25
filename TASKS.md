# Release 1 tasks
Only the CEO edits the status column (todo, doing, done, blocked).

| ID | Worker (Orca agent) | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- | --- |
| T1 | codex | Build the site, tests and CI per SPEC.md | - | All checks pass, pushed | todo |
| T2 | antigravity | Browser and usability testing, fix layout | T1 | Screenshots reviewed, checks pass, pushed | todo |
| T3 | copilot | Review code, math and production build | T2 | REVIEW.md pushed | todo |
| T4 | codex | Fix review findings | T3 | Each finding fixed or explained, checks pass | todo |
| T5 | copilot | Re-check the fixes | T4 | No open high or medium findings | todo |
| T6 | CEO | Open or update the PR, report to owner | T5 | CI green, owner has the summary | todo |
| T7 | owner | Test preview, approve, merge | T6 | Site live | todo |
