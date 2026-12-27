# Offrun (`offrun`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: founderly-inc
- License: Proprietary
- Language: unknown
- Interface: platforms=Desktop; install=Download the .dmg from offrun.dev/download (macOS 14+, Apple Silicon or Intel; signed and notarized). Windows 10/11 .exe setup and Linux .deb/.AppImage are beta
- Model providers: Launches the coding agent CLIs you already have installed — Claude Code (claude), Codex (codex), AGY/Antigravity (agy), Grok Build (grok), and Muse Code (muse) — each signed in with your own account; the agents bring their own providers
- Feature flags (directory-reported):
  - mcp_support: unknown (unknown)
  - plugin_support: unknown (unknown)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: unknown (unknown)
  - plan_mode: unknown (unknown)

No repository record: repository source unavailable in this directory capture, not an absence of capability.

## Description

Highlight (site page `what_makes_it_special`): A free desktop workspace built around human attention rather than orchestration: it runs Claude Code, Codex, AGY, Grok Build, and Muse Code side by side in git worktrees, moves a chat to your next account when one hits its usage limit, and adds cross-agent peer review — a second agent reads each turn's diff, lists fixes, and only forwards them ...

(captured site page body (agents/offrun.md), not a verified repo-code finding)
Offrun is a desktop app from Founderly, Inc. for developers juggling more than one coding agent, and its stated focus is the human's attention, not agent-to-agent orchestration. A chat is one agent on one task; several run at once, each in its own git worktree so two agents can change one repository without touching each other's files, and the home screen shows who is running, who is waiting on you, and who has an unread answer. Account limits are treated as fleet capacity: add a second Claude or ChatGPT login and a chat moves to it automatically when the first runs out, with the next agent able to pick up a chat when logins are exhausted. Its differentiating feature is peer review — pick a reviewer agent and a second CLI reads what each turn changed, lists what to fix, never edits code itself, and holds its findings until you forward them. The app is free on macOS (signed and notarized), with Windows and Linux builds in beta; it bundles no models and no agents, requiring at least one of the supported ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/offrun.md)
