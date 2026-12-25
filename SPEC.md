# Release 1 specification
## Stack
Astro + TypeScript, static output in dist/. Vitest for unit tests, Playwright for browser tests.

## Structure
src/data/tools.ts, src/lib/attendance.ts, src/pages/index.astro,
src/pages/tools/attendance-calculator.astro, tests/attendance.test.ts, tests/site.spec.ts,
.github/workflows/ci.yml

## Homepage
Site name, one-line description, Student Tools section built from tools.ts.
Show only tools that work. Adding a tool = one entry, one page, tests.

## Calculator
Inputs: attended P, held T, target t (default 75). All whole numbers.
Show current attendance (P / T * 100, two decimals at most). Never use the rounded value in calculations.
- T = 0 (and P = 0): ask the student to enter classes once some are held.
- P / T at or above target (100*P >= t*T): can skip floor((100*P - t*T) / t).
  If that is 0, say they cannot skip the next class.
- Below target, t < 100: must attend the next ceil((t*T - 100*P) / (100 - t)) classes.
- Below target, t = 100: the target cannot be reached.
- Errors: blank, non-number, negative, decimal, P > T, t outside 1-100, above 100000.
Add a note: colleges may count attendance differently.

## Required test cases (P/T, target -> result)
36/40, 75 -> skip 8
30/40, 75 -> skip 0
20/40, 75 -> attend 40
0/10, 75 -> attend 30
10/10, 100 -> skip 0
9/10, 100 -> unreachable
0/0, 75 -> no classes yet
41/40, 75 -> error

## Quality
No sideways scroll at 360px. Labelled inputs, keyboard usable, results announced to screen readers,
readable contrast in light and dark.

## Browser tests and CI
Scripts `test` (Vitest, run once) and `test:e2e` (Playwright against the built site).
Screenshots at 360, 768 and 1440px go to screenshots/ (git-ignored).
CI workflow name `CI`, job name `check`, on pull requests and pushes to main:
npm ci, npm test, npm run build, install Playwright Chromium, npm run test:e2e,
upload screenshots/ as an artifact.
