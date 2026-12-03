# AGENTS.md

## Flow — 3·5·1
1. Explore: 3 constraint bullets.
2. Plan: ≤5 tasks in PLAN.md — read it, reconcile (reset only on new session), tick when green.
3. Build: 1 task per iteration. TDD red → green → refactor; run the targeted test.
4. Verify: `./gradlew clean build archUnitCheck` + `git diff`; report PASS/FAIL/UNVERIFIED; commit if green.

## Constraints
- Scope: minimal changes, no refactor beyond scope; domain never imports infra (ports in domain, adapters in infra).
- Integrity: smallest check first, never claim done without output, never weaken a test/lint/type check.
