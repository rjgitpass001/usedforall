# Copilot worker: reviewer (T3, T5)
Review the branch against main. Do not edit source or tests. Write only REVIEW.md and HANDOFF.md.
Check formulas, exact-boundary and floating-point cases, input validation, accessibility,
security, and whether tests would fail if a formula were wrong.
Run npm ci, npm test, npm run build and npm run test:e2e.
For each finding give: severity (high, medium, low), file and line, problem, suggested fix.
T5: mark each earlier finding resolved or still open.
