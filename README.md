# Mini Flow

A one-file agentic workflow for live coding. It gives an AI coding agent just enough structure to work in small, testable steps — without the ceremony of a spec framework.

## Contents

- `AGENTS.md` — the workflow the agent follows.

Everything else (`PLAN.md`, tests, code) is produced during the session.

## Usage

1. Put `AGENTS.md` in your live coding repo. The agent loads it automatically — no special prompt needed.
2. Give it the challenge description however is convenient: paste it into the prompt, link it, or drop it in a local file.

`PLAN.md` is a scratch file, rewritten only when a session/challenge starts; follow-up requests update it in place. Delete it between sessions — or add it to `.gitignore` — if you don't want a stale plan swept into a commit.

## The flow

| Step | What happens | Output |
| --- | --- | --- |
| Explore | Read the challenge, extract constraints | 3 bullets |
| Plan | Break the work into ≤5 ordered tasks | `PLAN.md` (read first, reconciled per request) |
| Build | One task per iteration: failing test → pass → refactor → targeted test | working code, targeted test green |
| Verify | Full build, architecture check, diff review, report | commit, or fix and re-run |

## Customizing

- **Build tool:** commands default to Gradle. For Maven, use `./mvnw -Dtest=<Class> test` for the targeted check and `./mvnw clean verify` for the final gate, with ArchUnit bound to the `test` phase.
- **Architecture rule:** `archUnitCheck` assumes a `domain/` → `infra/` dependency rule with an ArchUnit test enforcing it. Drop both the constraint and the task if the challenge is too small for that split.
- **Sizing:** ≤5 tasks and 3 constraint bullets are tuned for a live session; adjust to taste.

## Why it's small

No spec files, no generated plans beyond `PLAN.md`, no tooling to install. Commands are written out explicitly so the agent runs checks instead of guessing them.
