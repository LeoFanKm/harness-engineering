# Research Map

## What changed in the public discourse

The last visible shift in agent engineering is not “which model writes more code”.
It is “which harness makes that code legible, reviewable, and resistant to drift”.

The sources below all push in the same direction:

- keep root context short
- move durable knowledge into versioned files
- force proof before claiming success
- treat migrations as closure problems
- raise autonomy only after fences exist

## Primary sources

### OpenAI, February 11, 2026
Title: Harness engineering for coding agents
Link: https://openai.com/index/harness-engineering/

High-signal points:

- `AGENTS.md` should be a table of contents, not a novel.
- The real knowledge base should live in docs, plans, schemas, and scripts.
- Legibility for the agent matters more than human aesthetic preference.
- Quality now shifts from “can write code” to “can judge and shape code”.
- Recurring cleanup becomes normal because cheap code generation produces slop.

### OpenAI, January 23, 2026
Title: Unrolling the Codex agent loop
Link: https://openai.com/index/unrolling-the-codex-agent-loop/

High-signal points:

- Codex aggregates repo instructions from root to current working directory, under a size cap.
- Skills are progressively disclosed: metadata first, body later.
- Long runs compact, so important state should be written to disk.
- The harness owns prompts, tools, sandbox rules, and context injection.

### Anthropic, March 3, 2026
Title: Claude Code Best Practices for Agentic Search and Coding
Link: https://www.anthropic.com/engineering/claude-code-best-practices

High-signal points:

- `CLAUDE.md` should stay concise and evolve as patterns repeat.
- Subagents help separate search and implementation workloads.
- Agentic coding works better when repository conventions are explicit and local.

### Clawpond / local source mirror
Title: 用 AI 写了 80 万行代码之后，我开始重新理解 AI 代码治理
Canonical URL requested by user: https://clawpond.com/blog/ai-code-governance-80w-lines
Local source used for full-text analysis: `src/pages/blog/AiCodeGovernance80w.tsx`

High-signal points:

- Governance is closure, not just refactoring.
- Always inventory across `entry`, `service`, `storage`, `sidecar`.
- Name one source of truth.
- Classify paths as `current`, `compat`, `deprecated`, `dead`.
- Block old paths from growing before attempting full cleanup.
- Put governance rules into project context files and task prompts.

### LangChain, February 2026
Title: Improving Deep Agents with Harness Engineering
Link: https://blog.langchain.com/improving-deep-agents-with-harness-engineering/

High-signal points:

- Stronger agents still fail without deterministic context and completion checks.
- Build, self-verify, and loop detection belong in the harness, not in hope.
- Production traces matter because offline intuition is not enough.

### LangChain, March 10, 2026
Title: You don't know what your agent will do until it's in production
Link: https://blog.langchain.com/you-dont-know-what-your-agent-will-do-until-its-in-production/

High-signal points:

- Production observability for agents must capture trajectories, tools, prompts, and review loops.
- Silent failure modes only show up under real-world entropy.

### ETH Zurich / DeepMind, February 2026
Title: Agents.md Context Files Evaluation
Link: https://arxiv.org/abs/2602.11988

Supporting explainers:

- https://www.emergentmind.com/papers/2602.11988
- https://agentic-academy.ai/posts/agents-md-context-files-evaluation/

High-signal points:

- Auto-generated context files often hurt both cost and task success.
- Human-written context helps only when it stays minimal and non-redundant.
- Context files are most useful when they contain non-obvious repository facts.

### Simon Willison, March 2026
Links:

- https://simonwillison.net/guides/agentic-engineering-patterns/anti-patterns/
- https://simonwillison.net/guides/agentic-engineering-patterns/agentic-manual-testing/
- https://simonwillison.net/guides/agentic-engineering-patterns/better-code/

High-signal points:

- Do not dump unreviewed agent output on collaborators.
- Manual or browser testing is often the real proof, not static confidence.
- Cheap refactors make ongoing cleanup rational instead of heroic.

## Last-7-days community heat, March 5 to March 12, 2026

These are not the deepest technical sources, but they are strong signal for what practitioners are actually worried about right now.

### Reddit: review is becoming the bottleneck

Search links:

- https://www.reddit.com/r/ClaudeCode/search/?q=%22Introducing%20Code%20Review%2C%20a%20new%20feature%20for%20Claude%20Code%22&restrict_sr=1&sort=top&t=week
- https://www.reddit.com/r/ClaudeAI/search/?q=%22Introducing%20Code%20Review%2C%20a%20new%20feature%20for%20Claude%20Code%22&restrict_sr=1&sort=top&t=week

Signal:

- teams want deeper review passes on risky diffs
- users are assembling multi-agent review stacks
- nobody trusts blind auto-approval anymore

What it means for this skill:

- treat review as a harness problem
- keep PRs small
- require verification evidence before review polish

### Reddit: async babysitting is becoming normal

Search link:

- https://www.reddit.com/r/ClaudeCode/search/?q=%22%2Floop%22&restrict_sr=1&sort=top&t=week

Signal:

- scheduled maintenance, CI babysitting, and long-running agent loops are becoming standard practice

What it means for this skill:

- isolate background work
- write handoffs to disk
- stop on risky or irreversible actions

### Reddit: benchmark your own repo, not a toy benchmark

Search link:

- https://www.reddit.com/r/codex/search/?q=%22railsbench.com%22&restrict_sr=1&sort=top&t=week

Signal:

- practitioners increasingly care about harness plus repo fit, not abstract leaderboard wins

What it means for this skill:

- create repo-specific evals
- separate correctness, completeness, code quality, and verification quality

### X: short context files and layered routing still dominate practical advice

Search links:

- https://x.com/search?q=%22AGENTS.md%22%20Codex&src=typed_query&f=live
- https://x.com/search?q=%22Claude%20Code%22%20%22code%20review%22&src=typed_query&f=live
- https://x.com/search?q=%22CLAUDE.md%22%20agentic%20coding&src=typed_query&f=live

Signal:

- the working consensus still favors short root files, layered docs, and proof-heavy workflows over giant prompt dumps

## What we borrowed from `pua-skill`

The page itself is difficult to fetch cleanly in this environment, but its public title and secondary coverage are enough to recover the structural cues:

- hard imperative tone
- escalation ladder instead of gentle suggestions
- mandatory checklist
- explicit methodology
- no “soft done” language

What this skill copies is the delivery form, not the subject matter.
The subject here is repo harnesses, governance, and proof.

## Distilled design rules

1. Use root context for routing, not for explanation.
2. Put durable knowledge into docs, plans, schemas, and scripts.
3. Demand proof, not confidence.
4. Treat migrations as closure problems.
5. Benchmark on your own repo.
6. Scale autonomy only after review, eval, isolation, and rollback fences exist.
