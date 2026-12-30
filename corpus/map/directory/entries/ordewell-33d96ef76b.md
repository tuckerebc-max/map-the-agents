# Ordewell (`ordewell`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: ordewell
- License: Apache-2.0
- Language: TypeScript
- Interface: platforms=CLI, Desktop, IDE; install=curl -fsSL https://ordewell.ai/install.sh | sh (standalone terminal binary); npm install -g ordewell; brew install ordewell/tap/ordewell; desktop app from ordewell.ai/download (dmg/exe/AppImage/deb); VS Code extension from the Marketplace
- Model providers: Claude Code, Codex, OpenCode, GitHub Copilot CLI, Qwen Code, Cline, Gemini CLI, Cursor (installed agents bring their own providers); built-in in-process runner on OpenRouter, Anthropic, Google, DeepSeek, Moonshot/Kimi, xAI, or any OpenAI-compatible endpoint via API key
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: unknown (unknown)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: unknown (unknown)
  - plan_mode: True (reported)

Repository map entry: [ordewell/ordewell](../../repos/ordewell/ordewell.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): Turns one goal into an editable plan graph of tasks that each get their own runner, model and effort — installed coding-agent CLIs run in parallel git worktrees side by side with Ordewell's own in-process runner, which needs only a provider API key, and a task passes only on evidence reported through task_complete.

(captured site page body (agents/ordewell.md), not a verified repo-code finding)
Ordewell grew out of the juggling problem of running several coding agents at once: instead of a wall of tabs, one planner conversation reads the repository, asks what is vague, and writes a plan graph whose tasks carry dependencies, runners, models, effort levels and modes that you can edit before anything runs. Independent tasks execute in parallel, each in its own git worktree, dependent tasks wait, and a merge conflict gets a repair attempt before it reaches you; a task passes only when its agent reports through task_complete or a script exits cleanly, with check-and-fix loops that repeat a check and its fix until it passes or hits a round limit. Two kinds of model do the work: a harness planner (a coding agent planning on its own sign-in) or an API planner on your key, and runners — either installed coding-agent CLIs such as Claude Code, Codex, OpenCode, Copilot CLI, Qwen Code, Cline, Gemini CLI or Cursor, or Ordewell's built-in in-process runner that calls a provider API with the key Ordewell already holds and needs no installed CLI. Autonomy is a dial: by default you approve the plan, answer checkpoints and merge, and ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/ordewell.md)
