# AGENTS.md

## Flow
1. **Explore** — Read the request; summarize constraints in 3 bullets.
2. **Plan** — Treat `PLAN.md` as the single source of truth, not scratch. Read it before writing.
   - Continuation of the current objective → keep the plan: mark finished tasks `[x]`, add or adjust only what's unfinished.
   - Different objective → move old tasks under `## Done`, then plan the new one.
   - Overwrite the whole file only for a new session/challenge, and say so. Never silently drop an unfinished task. Keep ≤5 active (`[ ]`) tasks, and state in one line which case you chose.
3. **Build** — One task per iteration, no batching. TDD: no production code before a failing test → pass → refactor → `./gradlew test --tests "<changed-class>"`. Check the task off in `PLAN.md` once its test is green.
4. **Verify** — `./gradlew clean build archUnitCheck` + `git diff` review. Commit if green; if red, fix and re-run. Report every check as `PASS` / `FAIL` / `UNVERIFIED (reason)`.

## Constraints
- Keep changes minimal; no refactoring beyond the challenge scope.
- `domain/` never imports `infra/`: ports live in `domain/`, adapters in `infra/`, injected via ports in tests. Enforced by `archUnitCheck`.
- Run the smallest relevant check first; expand only when the touched area requires it. Never claim done without observed output.
- Never weaken a test, lint rule, or type check to make a change pass.
