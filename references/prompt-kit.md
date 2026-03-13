# Prompt Kit

Use these as starting points. Replace placeholders with repo-specific facts.

## 1. Repo Legibility Audit

```text
Use $harness-engineering.

Do not edit code yet.

Audit this repository as an agent workspace:

1. Find the root context files (`AGENTS.md`, `CLAUDE.md`, etc.) and say whether they are lean, bloated, stale, or missing.
2. Identify the current system of record for architecture, plans, specs, and commands.
3. List the build, test, lint, and typecheck commands the agent should trust.
4. Identify missing guardrails: CI, hooks, scripts, structural tests, branch rules, review gates.
5. Recommend the smallest 3 structural changes that would make future agent runs safer and more legible.

Do not patch until the audit is explicit and prioritized.
```

## 2. Migration Governance

```text
Use $harness-engineering.

Help me govern this migration, but do not start editing code yet.

First:

1. Inventory this capability across four layers:
   - entry
   - service
   - storage
   - sidecar
2. Name the single source of truth that should keep evolving.
3. Classify all other paths as `current`, `compat`, `deprecated`, or `dead`.
4. Identify which old paths are still growing.
5. Propose the smallest anti-backflow guardrails:
   - import bans
   - lint rules
   - CI checks
   - static scans
   - compat wrappers
6. Define delete conditions for each legacy path.

Only after that, propose a phased closure plan.
```

## 3. Verification-First Implementation

```text
Use $harness-engineering.

Implement this task, but you must not stop at “the code looks right”.

Before finishing:

1. State the intended verification plan.
2. Run the fastest relevant tests.
3. Read the full output, not just the exit code.
4. Compare the result against the original task spec, not against your own implementation.
5. If UI or behavior changed, run a manual or browser-level check, or explain exactly why you could not.
6. Report:
   - what you verified
   - what you did not verify
   - what still needs human judgment
```

## 4. Review Gate

```text
Use $harness-engineering.

Review this change as a harness engineer, not as a cheerleader.

Prioritize:

1. bugs and regressions
2. migration backflow and duplicate paths
3. weak or missing verification
4. unsafe autonomy or risky commands
5. places where a human rule should become a script, lint, hook, or CI check

Return severity-ordered findings first.
If no findings remain, say what residual risks or testing gaps still exist.
```

## 5. Handoff Before Compaction Or Background Work

```text
Use $harness-engineering.

Before clearing context, compacting, or leaving a long-running job behind, write a handoff file to disk.

The handoff must contain:

- goal
- current branch or worktree
- files changed or likely to change
- commands already run
- verification already done
- source of truth and invariants
- open risks
- exact next step

Then continue only from the handoff file, not from memory.
```

## 6. Build A Repo-Specific Eval

```text
Use $harness-engineering.

Design a small benchmark for this repository.

1. Sample a set of past issues or PRs that represent good engineering work.
2. Infer task specs without leaking the final implementation.
3. Define scoring for:
   - correctness
   - completeness
   - code quality
   - verification quality
4. Recommend which agent configurations to compare.
5. Keep the benchmark cheap enough to rerun after major harness changes.
```
