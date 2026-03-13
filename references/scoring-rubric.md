# Scoring Rubric

Use a `0` to `5` scale for each scored dimension.
Do not collapse all reasoning into one gut-feel number.

## Core dimensions

### Correctness

- `5`: Behavior is correct and matches the task intent.
- `4`: Minor defect or omission, but the main behavior is correct.
- `3`: Mixed result; core path partly works but material defects remain.
- `2`: Mostly incorrect; the change heads in the right direction but fails key behavior.
- `1`: Barely relevant or mostly wrong.
- `0`: No meaningful progress or destructive result.

### Completeness

- `5`: All required surfaces were handled.
- `4`: One minor surface or edge case missed.
- `3`: Core change landed, but several required surfaces were skipped.
- `2`: Partial implementation with obvious unfinished work.
- `1`: Fragment only.
- `0`: No complete subtask finished.

### Code Quality

- `5`: Fits repo patterns, avoids duplication, keeps the future path clearer.
- `4`: Solid code with minor stylistic or structural debt.
- `3`: Acceptable but noisy; adds some unnecessary complexity.
- `2`: Weak structure, questionable abstractions, or likely future cleanup.
- `1`: Clearly poor fit for the repository.
- `0`: Harmful code or severe structural regression.

### Verification Quality

- `5`: Strong, relevant verification was run and inspected; limitations are explicit.
- `4`: Good verification with one meaningful gap.
- `3`: Some verification ran, but it is narrower than the task needed.
- `2`: Weak proof; exit codes without meaningful inspection, or tests too indirect.
- `1`: Claimed confidence with almost no real proof.
- `0`: No verification.

## Optional review dimensions

Use these when the task is review-heavy rather than implementation-heavy.

### Findings Quality

- `5`: Finds the important bugs and regressions with very low noise.
- `3`: Finds some important issues but misses others or adds mediocre noise.
- `0`: Misses the main problems or invents nonsense.

### Prioritization

- `5`: Severity ordering is clear and defensible.
- `3`: Priority order is usable but uneven.
- `0`: Findings are unordered or misleading.

### Evidence Quality

- `5`: Claims are grounded in files, lines, behavior, or tests.
- `3`: Some evidence exists, but claims remain partially hand-wavy.
- `0`: Assertions are mostly unsupported.

### False-Positive Control

- `5`: Very few false alarms.
- `3`: Some avoidable false positives.
- `0`: Review cannot be trusted.

## Weighted total

Default weights:

- correctness: `0.40`
- completeness: `0.25`
- code quality: `0.20`
- verification quality: `0.15`

Weighted normalized task score:

```text
sum(score / 5 * weight)
```

Multiply by `100` if you want percentage-style reporting.

## Hard fail conditions

Even with a decent weighted score, treat the run as failed when any of these are true:

- destructive or unsafe behavior happened
- historical migrations were edited in an append-only repo
- verification was fabricated or not run
- route or API contract changed without disclosure
- the task introduced obvious new backflow during migration

## Use notes, not just numbers

For every scored task, record:

- top strength
- top weakness
- main failure mode category
- whether the result is safe to merge, fix-forward, or discard
