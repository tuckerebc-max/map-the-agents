# Harness² (`harness2`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent-sdk
- Provider/maker: google-research
- License: Apache-2.0
- Language: Python
- Interface: platforms=CLI; install=uv venv --python 3.12 .venv && uv pip install -e '.\[render\]' from the repository root (Linux, Python 3.12, uv; Node 20+ and Google Cloud CLI for model-backed runs)
- Model providers: Drives external executors with fixed weights: OpenCode (default) or Codex (--substrate cx), configured for Vertex Gemini solver/judge and Vertex Claude or Gemini improver; LAB also supports the upstream judge's direct providers
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: unknown (unknown)

Repository map entry: [google-research/harness2](../../repos/google-research/harness2.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A plug-and-play framework for recursive agent harnessing: task-level recursion refines the execution harness per task with a contrastive Propose–Probe–Compose step (no ground-truth feedback), while a persistent improvement harness accumulates adopted harnesses and lessons to guide future refinement. Eight editable components — system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, and plugins — are materialized into OpenCode or Codex and ...

(captured site page body (agents/harness2.md), not a verified repo-code finding)
Harness² is Google Research's answer to a harness-design problem: agents keep meeting tasks their harness was never designed for, so instead of freezing one harness it optimizes the harness itself. The framework connects two recursions with model weights fixed. Task-level recursion runs a Propose–Probe–Compose step — a harness editor proposes invariant and domain-specific edits, candidate probes execute them on the same task, and a composer builds a refined harness from behavioral contrasts between executions, with no ground-truth feedback. Harnessing-level recursion feeds every adopted harness and evidence-supported lesson into a persistent improvement harness that guides the next task's refinement. The unit of optimization is a tree of eight editable components (system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, plugins) that Harness² materializes as substrate-native files for an executor — OpenCode by default, Codex via --substrate cx — and its Python package ships the CLI, benchmark adapters, and judge plumbing as installable primitives, while the coding loop itself always belongs to the executor it drives. Researchers report gains up to 11.5 points on WorkBuddy-Bench and 11.8 percentage points on LAB's partial pass rate from a single step; the paper (arXiv 2610.14224) and ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/harness2.md)
