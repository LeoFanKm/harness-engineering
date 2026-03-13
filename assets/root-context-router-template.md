# Root Context Router Template

Use this as a starting point for a short `AGENTS.md` or `CLAUDE.md`.
Keep it under budget. Route out; do not explain everything here.

## Repo Identity

One sentence on what the repository is and what matters most.

## Trusted Commands

- build: `...`
- test: `...`
- lint: `...`
- typecheck: `...`
- run locally: `...`

## Source-of-Truth Docs

- architecture: `docs/...`
- product or spec: `docs/...`
- migrations or data model: `docs/...`
- deployment or runbook: `docs/...`

## Working Rules

- default package manager: `...`
- do not edit generated files under: `...`
- prefer these directories for new work: `...`
- forbidden or risky actions: `...`

## Migration Rules

When a task involves migration, unification, deprecation, or compatibility:

- inventory across `entry`, `service`, `storage`, `sidecar`
- name the source of truth
- classify paths as `current`, `compat`, `deprecated`, `dead`
- do not add new logic to `compat` or `deprecated`
- leave at least one anti-backflow guardrail behind

## Verification Rules

Do not stop at “the diff looks right”.
Run the fastest meaningful verification and read the output.
If behavior changed and UI is involved, do a manual or browser-level check when practical.
