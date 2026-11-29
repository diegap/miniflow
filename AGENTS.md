# AGENTS.md

## Flow
1. **Explore** — Read the challenge description; summarize constraints in 3 bullets.
2. **Plan** — Write ≤5 numbered tasks to `PLAN.md`.
3. **Build** — One task per iteration, no batching. TDD: no production code before a failing test → pass → refactor → `./gradlew test --tests "<changed-class>"`.
4. **Verify** — `./gradlew clean build archUnitCheck` + `git diff` review. Commit if green; if red, fix and re-run. Report every check as `PASS` / `FAIL` / `UNVERIFIED (reason)`.

## Constraints
- Keep changes minimal; no refactoring beyond the challenge scope.
- `domain/` never imports `infra/`: ports live in `domain/`, adapters in `infra/`, injected via ports in tests. Enforced by `archUnitCheck`.
- Run the smallest relevant check first; expand only when the touched area requires it. Never claim done without observed output.
- Never weaken a test, lint rule, or type check to make a change pass.
