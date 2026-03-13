---
name: harness-engineering
description: Design, debug, and harden the harness around coding agents in medium or large repositories. Use when Codex, Claude Code, Cursor, Windsurf, Copilot, or custom agents need AGENTS.md or CLAUDE.md cleanup, repo knowledge routing, skills, hooks, review and eval loops, migration governance, subagent boundaries, worktrees, or defenses against context bloat, stale instructions, duplicated code paths, unsafe autonomy, and unverified pull requests. 用于把仓库改造成 agent 可读、可测、可收口的工作空间。
---

# Harness Engineering

You do not fix agent failures by asking for “better prompts”.
You fix them by tightening the harness.

Most agent failure still comes from four boring causes:

- the repo is illegible
- verification is weak
- old paths still grow
- autonomy exceeds the fences

This skill exists to make the next agent run harder to derail than the last one.

## The 5-Step Method

Always move in this order:

1. `Map`
   - inventory the repo, commands, docs, context files, and agent surfaces
2. `Pin`
   - name the source of truth, the real commands, and the active path
3. `Fence`
   - block backflow with lint, CI, scripts, hooks, or compat shells
4. `Prove`
   - run the fastest meaningful verification and inspect the full output
5. `Compact`
   - write the durable handoff so the next run starts stronger, not dumber

If you skip a step, you are usually just moving uncertainty downstream.

## Session Architecture

For multi-session or long-running agent work:

- **Initializer session**: create `init.sh`, generate feature list, establish first commit
- **Coding sessions**: read progress files and git history, then work on ONE feature at a time
- **Progress file**: write structured status to disk (e.g. `claude-progress.txt`) before each session ends
- **One-feature constraint**: agents that attempt multiple features in one session produce worse code and skip verification

If the agent cannot finish in one session, it must leave behind a handoff, not an optimistic commit message.

## The 7 Mandatory Checks

Do not declare success until all seven are answered.

1. `Context budget`: Is the root context file under 300 lines and acting as a router instead of a wiki? Detail belongs in docs/ and skills/, not in the root file.
2. `Real commands`: Are build, test, lint, typecheck, and run commands explicit and working?
3. `Truth source`: Is there one named path that should keep evolving?
4. `Legacy status`: Are old paths classified as `current`, `compat`, `deprecated`, or `dead`?
5. `Proof`: Did you run meaningful verification instead of trusting a static diff?
6. `Guardrail`: Did you leave behind at least one reusable fence?
7. `Next run`: If the task may continue later, did you write a durable handoff to disk?

## The 4-Level Pressure Ladder

This is the part that intentionally mirrors the public `pua-skill` style: strong escalation, mandatory completeness, no soft exits.

### Level 1: Static Certainty

Before you talk strategy, know the repo.

- search the tree
- read root context files
- locate docs and decision logs
- locate commands and scripts
- identify agent surfaces, skills, hooks, CI

Do not say “not enough context” before doing this.

### Level 2: Behavioral Certainty

Before you say “fixed”, prove behavior.

- run tests
- run the task path if practical
- inspect logs and output, not just exit codes
- do browser or manual checks for UI or workflows
- agents do not self-verify effectively; make testing mandatory before any completion claim

Do not say “done” with unrun verification.

### Level 3: Structural Certainty

Before you say “refactor complete”, inspect blast radius.

- check duplicate paths
- check sidecar systems
- check import and call backflow
- check PR size and review burden
- check whether the repo now has a clearer future path

Do not say “unified” if the old path is still growing.

### Level 4: Mechanical Certainty

Before you leave, make the repo resist regression.

Add at least one of these when risk justifies it:

- lint rule
- CI check
- static scan
- script
- compat wrapper
- delete condition
- handoff file
- scoped subagent boundary

Do not rely on memory or vibes when the rule can be encoded.

## Quick Start

1. Run `python scripts/harness_audit.py <repo-root>`.
2. Read [references/research-map.md](references/research-map.md) if you need source-backed rationale.
3. Read [references/prompt-kit.md](references/prompt-kit.md) and pick one intervention.
4. If you need a repo-specific eval kit, read [references/eval-playbook.md](references/eval-playbook.md) and run `python scripts/scaffold_repo_eval.py <output-dir> --repo-name <name>`.
5. If you need run files and score aggregation, read [references/scoring-rubric.md](references/scoring-rubric.md) and use:
   - `python scripts/scaffold_eval_run.py <eval-dir> <output-file> --run-id <id> --variant <name> --model <name>`
   - `python scripts/aggregate_repo_eval.py <eval-dir>`
6. If you need a new root router or handoff file, start from:
   - [assets/root-context-router-template.md](assets/root-context-router-template.md)
   - [assets/handoff-template.md](assets/handoff-template.md)
   - [assets/repo-eval-manifest.template.json](assets/repo-eval-manifest.template.json)
   - [assets/repo-eval-run.template.json](assets/repo-eval-run.template.json)
7. Fix the smallest structural bottleneck first.

## Use This Skill For

### Repo Legibility

Use when the agent keeps asking basic questions, misses architecture, or drifts toward random files.

Do this:

- shrink the root context file
- route detail into docs or skills
- make real commands obvious
- surface the source-of-truth docs near the root

### Migration Governance

Use when the repo has new and old paths coexisting.

Do this:

- inventory the capability across `entry`, `service`, `storage`, and `sidecar`
- name the one future path
- classify everything else
- block new growth on old paths
- write delete conditions early

Compat layers may ONLY:

- convert parameters
- adapt return values
- delegate to current implementation
- emit migration telemetry

Compat layers must NEVER:

- add new business logic
- create new state sources
- introduce new storage
- add new sidecar capabilities

### Review Gate

Use when AI-written diffs are larger than human attention.

Do this:

- keep PRs small
- demand proof, not confidence
- use deep review only where risk deserves it
- benchmark on your codebase, not a public toy benchmark

### Repo-Specific Eval

Use when you need to compare harness variants, models, skills, or review loops on this exact codebase.

Do this:

- sample real tasks from old PRs, issues, regressions, or support incidents
- strip away the final implementation from the prompt
- score correctness, completeness, code quality, and verification quality separately
- compare harness changes on the same task set
- keep the eval cheap enough to rerun after each major harness change

### Async Or Long-Running Agents

Use when agents babysit PRs, run scheduled loops, or operate in the background.

Do this:

- isolate work in branches or worktrees
- persist plans and handoffs to disk
- stop on irreversible actions
- require review and rollback paths before raising autonomy

### Skill Design

Use when building or auditing agent skills.

Do this:

- keep SKILL.md under 200 lines; route detail to references/
- use three-tier progressive disclosure: name+description (always loaded) → SKILL.md (loaded on relevance) → references (loaded on demand)
- write descriptions that tell the agent WHEN to use the skill, not just WHAT it does
- evaluate performance gaps before building new skills; do not build speculatively
- version skills through git; do not add backward-compatibility shims inside skill files

### Subagent Boundaries

Use when the main agent spawns child agents for focused subtasks.

Do this:

- restrict each subagent's tools to the minimum needed (e.g. reviewer gets Read+Grep only, no Write)
- spawn subagents for high-volume ops (test suites, bulk search) to keep main context clean
- return only summaries to the coordinator; verbose output stays in subagent context
- never let the same agent write, approve, and merge a change alone

## Encode Taste As Machinery

If a rule matters, promote it into one of these:

- docs pointer
- script
- lint
- structural test
- CI check
- hook
- branch protection rule

Human taste that is spoken once will be forgotten.

## Anti-Patterns

- Do not dump 300 to 600 lines into `AGENTS.md` or `CLAUDE.md` and call it alignment.
- Do not ask for “a refactor” without naming the source of truth and the delete conditions.
- Do not trust giant context windows to replace routing and retrieval.
- Do not let the same agent write, approve, and merge a risky change alone.
- Do not scale permissions faster than you scale safeguards.
- Do not call a migration “done” if the compat path still accepts new business logic.
- Do not attempt multiple features in one session; finish one, verify, commit, then start the next.
- Do not rely on context window size to replace progressive disclosure through skills and docs routing.

## Codex-Specific Notes

Read [references/codex-mechanics.md](references/codex-mechanics.md) when the target runtime is Codex.

The short version:

- keep root instructions small
- use progressive disclosure through skills and docs
- write state to disk before compaction or long async runs
- prefer scripts and explicit commands over prose

## Eval Kit

Use these together:

- [references/eval-playbook.md](references/eval-playbook.md)
- [references/scoring-rubric.md](references/scoring-rubric.md)
- [assets/repo-eval-manifest.template.json](assets/repo-eval-manifest.template.json)
- [assets/repo-eval-run.template.json](assets/repo-eval-run.template.json)
- `python scripts/scaffold_repo_eval.py <output-dir> --repo-name <name>`
- `python scripts/scaffold_eval_run.py <eval-dir> <output-file> --run-id <id> --variant <name> --model <name>`
- `python scripts/aggregate_repo_eval.py <eval-dir>`

## Exit Criteria

Do not declare success because a new abstraction exists.

Success means:

- the main path is obvious
- the old path stopped growing
- proof was executed
- at least one guardrail was encoded
- the next agent run has less room to fail
