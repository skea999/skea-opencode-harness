# Project Context

Stack: TBD. Auto-detect at runtime.

## Artifacts and Temp Files

All artifacts + temp files — build output, test results, scan reports, logs — go under `artifacts/<tool-or-task>/` (e.g. `artifacts/tests/2026-10-16T1200/`). One subfolder per tool/agent/run. Never write host `/tmp` or outside workspace. `artifacts/` gitignored (only `.gitkeep` tracked).

## Artifact Retention

Keep LAST 3 versions per artifact subfolder. New run → prune older. Artifacts never fill host disk.

## Docs

- `docs/global-setup.md` — host + global environment setup (OpenCode V2)
- `docs/update.md` — update procedure for all components
- `docs/repo-setup.md` — how to use this template

## Deferred (stack decision required)

package.json scripts, ROADMAP.md, CONTEXT.md.
