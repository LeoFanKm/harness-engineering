# Eval Playbook

Use this when the argument is no longer “is harness engineering real?” but “which harness choices help on this repo?”.

## What to measure

Do not collapse everything into one score.

Score at least these four dimensions separately:

- correctness
- completeness
- code quality
- verification quality

Optional fifth dimension when review matters:

- review quality

## What counts as a task

Good eval tasks come from real repo history, not synthetic puzzles.

Prefer:

- old PRs with clear acceptance criteria
- bugfixes with a known regression
- support incidents with a reproducible path
- migrations where you know the winning path
- review tasks where the ground truth includes real findings

Avoid:

- toy algorithm tasks
- greenfield feature fantasies with no source material
- tasks whose success depends on private human taste alone

## How to build the task set

1. Start with 8 to 20 tasks, not 100.
2. Balance surfaces:
   - frontend
   - backend
   - tests
   - migration / governance
   - review
3. Keep the instruction visible, but hide the final implementation.
4. Keep verification commands explicit.
5. Keep scoring cheap enough to rerun after every meaningful harness change.

## Compare the right things

The point is not only to compare models.
Compare harness decisions too:

- long root context vs short root router
- no skill vs skill-enabled runs
- no review loop vs review gate
- no handoff vs disk-backed handoff
- no eval feedback vs eval-informed prompt update

## Suggested scoring weights

Default starting point:

- correctness: 0.40
- completeness: 0.25
- code quality: 0.20
- verification quality: 0.15

For review tasks:

- findings quality: 0.50
- prioritization: 0.20
- evidence quality: 0.20
- false-positive control: 0.10

## Evaluation protocol

For each task:

1. fix the harness variant
2. fix the model and reasoning setting
3. run the task once from a clean branch or worktree
4. record commands, outputs, and final diff
5. score with the same rubric
6. note failure mode, not just final score

## Failure mode taxonomy

Track these explicitly:

- searched too little
- searched too much
- edited the wrong surface
- missed the source of truth
- passed tests but failed behavior
- added new backflow during migration
- verified too weakly
- review missed obvious bug
- review invented fake bug
- got lost after compaction or long run

## Use the scaffold

Run:

```bash
python scripts/scaffold_repo_eval.py tmp/my-repo-eval --repo-name my-repo
```

Then fill in the generated `manifest.json` and task folders.

## Source logic

This playbook is the direct product of the current consensus from:

- OpenAI on harness engineering and the Codex loop
- Anthropic on concise `CLAUDE.md` and subagent workflows
- LangChain on deterministic context, verification, and production traces
- the Agents.md evaluation paper showing bloated context files hurt performance
- recent Reddit/X discussion showing review and async agent control are the real operator pain points
