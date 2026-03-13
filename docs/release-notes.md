# Release Notes

## Positioning

Most teams do not have a model problem.

They have a harness problem.

This release turns that thesis into a public skill with three visible entry points:

- ClawPond landing page: [`https://clawpond.com/harness-engineering`](https://clawpond.com/harness-engineering)
- Skill detail page: [`https://clawpond.com/skills/harness-engineering`](https://clawpond.com/skills/harness-engineering)
- GitHub repo: [`https://github.com/LeoFanKm/harness-engineering`](https://github.com/LeoFanKm/harness-engineering)

## What Changed

1. The harness-engineering skill was packaged into a standalone public repo.
2. The site landing page was aligned with the current ClawPond visual language and now links directly to GitHub.
3. The public release chain now covers README surfaces, skill routes, schema, sitemap, and smoke tests together.

## What Ships Here

- Public skill definition: [`../SKILL.md`](../SKILL.md)
- Audit and eval scripts:
  - [`../scripts/harness_audit.py`](../scripts/harness_audit.py)
  - [`../scripts/scaffold_repo_eval.py`](../scripts/scaffold_repo_eval.py)
  - [`../scripts/scaffold_eval_run.py`](../scripts/scaffold_eval_run.py)
  - [`../scripts/aggregate_repo_eval.py`](../scripts/aggregate_repo_eval.py)
- Reference docs:
  - [`../references/prompt-kit.md`](../references/prompt-kit.md)
  - [`../references/eval-playbook.md`](../references/eval-playbook.md)
  - [`../references/scoring-rubric.md`](../references/scoring-rubric.md)
  - [`../references/research-map.md`](../references/research-map.md)

## OpenClaw Proof

- Root context shrank from `229` lines to `66`
- Historical benchmark: `92.0` review-loop vs `47.3` single-pass
- Release-chain tests now guard the ClawPond landing page, skill detail page, schema metadata, and sitemap alignment

## Community

- WeChat group: scan the QR code below for the OpenClaw / Harness Engineering community.

![OpenClaw 微信群二维码](../assets/wechat-qr-zh-v3.jpg)
