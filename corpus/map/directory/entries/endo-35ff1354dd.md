# Endo (`endo`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: longsurf-ai
- License: MIT
- Language: TypeScript
- Interface: platforms=Desktop; install=Download Endo.dmg for macOS (Apple Silicon) from downloads.longsurf.ai, or build from source with Node.js 24, Bun 1.4.2 and Just (just install, just desktop)
- Model providers: agents bring their own subscriptions and logins (Codex, Claude Code, Antigravity, Grok, OpenCode); OpenCode's native provider config also connects compatible endpoints
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: False (reported)

Repository map entry: [longsurf-ai/endo](../../repos/longsurf-ai/endo.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A Higher Order Harness that takes agents themselves as building blocks — switch between Codex, Claude Code, Antigravity, Grok and OpenCode mid-thread with full history carried over, and compose them into workflows like best-of-n that fan out across vendors on the subscriptions you already have.

(captured site page body (agents/endo.md), not a verified repo-code finding)
Endo comes from longsurf.ai — the team behind the OpenChart market tool, whose core this project grew out of — and its name from endomorphism: it takes agents and gives you back an agent. A harness runs one agent, sending prompts, running tools and keeping history; Endo is a Higher Order Harness that composes any of them. In one session you can switch between Codex, Claude Code, Antigravity, Grok and OpenCode mid-thread — each agent picks up the full history — or select any part of an answer and Dig In, opening a focused side conversation while the main thread stays clean. Across sessions, workflows fan work out: a workflow is a TypeScript file in your workspace where agent() calls any model from any provider, parallel() fans calls out and a session ID continues an earlier agent's conversation, with /best-of-n, /multi-turn-debate, /thesis-killer and /hypothesis-race shipping as built-ins, and schedules run any prompt later on a cron or once. Endo drives those harnesses natively through their own CLIs on the accounts you already have, streaming every provider through one protocol so answers, tool calls, permission prompts and history behave the same whichever model you pick, and it adds its own application tools (schedules, resources, transcript search) to the mix. The Mac app is the primary distribution, sessions persist across restarts so any agent ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/endo.md)
