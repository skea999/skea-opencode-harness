# skea-opencode-harness

OpenCode agent-harness template: conditional rules, agents, skills, and a pre-commit guardrail.

## What it is

A project harness for OpenCode V2. It ships:

- `AGENTS.md` — minimal always-loaded project context
- `.opencode/rules/` — rules loaded only when globs or keywords match
- `.opencode/agents/` — primary agents and subagents
- `.opencode/skills/`, `.agents/skills/` — bundled and installer-managed skills
- `.githooks/pre-commit` — secrets/PII scan guardrail
- `docs/` — setup, update, and agent guides

## Context model

Only `AGENTS.md` is always loaded. Rules under `.opencode/rules/` are injected on demand by the `opencode-rules` plugin:

| Rule | Loads for |
|------|-----------|
| `coding-standards.md` | code, refactor, security, naming |
| `containers.md` | docker, compose, helm, CI, tests, scans |
| `information-scan.md` | commit, push, secrets, PII |
| `session.md` | session, memory, commit, push, tag |
| `start-project.md` | new project, bootstrap, scaffold |
| `testing.md` | tests, coverage, TDD, SAST |
| `workflow.md` | plan, implement, commit, changelog |

## Start

```bash
git clone https://github.com/skea999/skea-opencode-harness.git
cd skea-opencode-harness
git config core.hooksPath .githooks
chmod +x .githooks/pre-commit
```

Then follow `docs/repo-setup.md`. Set the real stack in `AGENTS.md`.

## Requirements

OpenCode V2. Agent and skill packs are updated through `docs/update.md`.

## License

See `LICENSE`.
