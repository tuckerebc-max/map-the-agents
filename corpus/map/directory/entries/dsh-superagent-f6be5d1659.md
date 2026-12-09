# dsh-superagent (`dsh-superagent`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: deepseek-ai
- License: MIT
- Language: TypeScript
- Interface: platforms=Autonomous; install=Run inside DeepSeek Harness as a bundle/plugin: clone the repo, then have your coding agent read SETUP.md and follow it (installs the dsh-superagent profile into DSH; needs Node.js 22.19+/24+, pnpm, git, tmux, Python 3.8+, GitHub CLI)
- Model providers: DeepSeek Harness — the host runs the agent sessions and brings the model provider; workers use the dsh-superagent-worker preset, subagents DSH's standard preset
- Feature flags (directory-reported):
  - mcp_support: unknown (unknown)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: unknown (unknown)

Repository map entry: [deepseek-ai/dsh-superagent-prototype](../../repos/deepseek-ai/dsh-superagent-prototype.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A proactive one-repo agent that listens to GitHub (and optionally Feishu), opens a work item for each allowed request, runs it in its own DeepSeek Harness session and directory, and answers in the original conversation with a pull request — with an authorization gate so it acts only when asked or when a team-written rule allows.

(captured site page body (agents/dsh-superagent.md), not a verified repo-code finding)
dsh-superagent grew out of DeepSeek's own day-to-day development, with much of the engineering done by coding agents, and is published as a research prototype for one GitHub repository rather than a product: it is a bundle that runs inside DeepSeek Harness (DSH). It listens to GitHub and optionally Feishu; when someone the policy allows asks for work, an assessor session decides whether to accept, the engine opens a Ticket with a mandate, and an executor session — its own DSH session and directory, typically a git worktree — does the work and answers in the original conversation, often with a pull request. A web panel shows what needs a person, and the philosophy doc drives the design: take as little human attention as possible, so the agent acts only when asked or when a team-written rule allows, and speaks only when someone must act. The README is explicit that it is research code adapted for publication, not identical to the internal version, and asks operators to review and adapt it; the intended user is a team that wants to hand one repository's intake and delivery to an agent and watch the tickets flow. The coding itself ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/dsh-superagent.md)
