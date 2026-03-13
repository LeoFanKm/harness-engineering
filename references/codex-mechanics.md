# Codex Mechanics

These notes matter when the target runtime is Codex or a Codex-like harness.

## Prompt layering

OpenAI describes the prompt as a list of items with roles in priority order:

- `system`
- `developer`
- `user`
- `assistant`

Design implication:

- Put hard safety and process invariants in the highest-trust layer you control.
- Keep repo context small and precise, because lower-priority guidance still competes for attention.

## Project instruction loading

Codex aggregates project instructions from repo root to `cwd`, including `AGENTS.md` and overrides, subject to a size cap.

Design implication:

- Every extra line in a root context file steals room from the task and the code.
- Put narrow instructions near the code that needs them instead of bloating the root file.

## Skills are progressively disclosed

Skill metadata is loaded first. The body of `SKILL.md` and deeper references are loaded only after the skill is triggered.

Design implication:

- Make the skill description trigger-rich.
- Keep `SKILL.md` operational.
- Move evidence, templates, and detailed notes into `references/`.

## Compaction is real

Long Codex conversations compact. If the only copy of your plan lives in the thread, you will lose detail or spend tokens rebuilding it.

Design implication:

- Write plans, handoffs, decision logs, and benchmark notes to disk.
- Prefer resuming from files over resuming from memory.

## Tools are part of the harness

Tool definitions, sandbox rules, and environment context are part of what the model sees.

Design implication:

- Stable scripts beat prose.
- Explicit commands beat “you know what to do”.
- If a workflow matters often, expose it as a script or a skill.

## The sandbox boundary is narrow

In Codex, shell-tool sandbox instructions apply to the shell tool. Other tools have to enforce their own boundaries.

Design implication:

- Do not rely on the model alone for destructive-action safety.
- Use branch protection, hooks, CI, allow-lists, deny-lists, and repository rules.

## Exact-prefix stability matters

Codex prompt construction and caching reward stable prefixes.

Design implication:

- Keep stable boilerplate early.
- Put volatile diagnostics and temporary notes later.
- Avoid rewriting root instructions every hour unless they are genuinely stale.

## Direct operating biases worth respecting

The current Codex operating style strongly rewards:

- inspecting the codebase before making claims
- using fast local search instead of guessing
- parallelizing safe reads
- making real changes instead of endlessly proposing them
- validating after edits
- escalating risky or destructive actions instead of improvising

Design implication:

- Build harnesses that make inspection, validation, and bounded execution cheap.
- Remove anything that encourages guesswork or giant speculative plans.
