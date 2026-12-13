# GEAR (`gear`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent-sdk
- Provider/maker: rsi-gear
- License: MIT
- Language: TypeScript
- Interface: platforms=CLI; install=npm install --global rsi-gear@latest agent-hitch@latest (plus a task-agent runtime such as @deepseek-ai/dsh); or build matching source and use the Python SDK
- Model providers: Any: task agent and Meta agent are user-configured existing agents with their own providers (e.g. DSH + Luna, Codex + Astra, Pi)
- Feature flags (directory-reported):
  - mcp_support: False (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: False (reported)
  - hooks: True (reported)
  - plan_mode: unknown (unknown)

Repository map entry: [rsi-gear/gear](../../repos/rsi-gear/gear.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): An open evolutionary architecture for recursive self-improvement of LLM agent harnesses: seven callable optimization algorithms (GEPA, RandomSearch, OPRO, ACE, RRSI, DarwinX, Harness2) evolve an agent's prompts, tools, and workflows against a benchmark, with the task agent and the Meta agent allowed to use different models.

(captured site page body (agents/gear.md), not a verified repo-code finding)
GEAR starts from the observation that a model's harness — its instructions, tools, and workflows — is as decisive as the model, and that a harness can be evolved with feedback from real task evaluations. The framework runs a two-level loop: an inner loop in which a task agent executes benchmark tasks under a fixed harness configuration, and an outer loop in which a Meta agent analyzes trajectories and evaluation results, proposes candidate harness modifications, and retains the best candidate per the configured objective. Optimization touches only the components the user authorizes — prompts and policies, tools and hooks, skills and workflows, context management, with model-weight training experimental — and task execution runs through the separate Hitch evaluation runner, so GEAR itself never runs the tasks it scores. Teams use it through the Python SDK's Project.refine, the gear CLI, or a Refine Skill installed into Codex, Claude Code, or DSH, optimizing their own benchmarks in Harbor format.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/gear.md)
