# Lanes Desktop (`lanes`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: lanes-sh
- License: Proprietary
- Language: unknown
- Interface: platforms=Desktop; install=brew install --cask lanes-sh/lanes/lanes && open -a Lanes (macOS Ventura or later, universal binary; the app updates itself on launch)
- Model providers: delegates to the connected agent CLIs (Claude Code and OpenAI Codex run natively; other CLIs run as plain shell sessions); a Gateway research preview points sessions at Ollama, LM Studio, vLLM, OpenRouter, or z.ai via process environment
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: unknown (unknown)
  - claude_code_plugin: True (reported)
  - subagents: True (reported)
  - hooks: unknown (unknown)
  - plan_mode: True (reported)

No repository record: repository source unavailable in this directory capture, not an absence of capability.

## Description

Highlight (site page `what_makes_it_special`): A native macOS app that puts every agent session on an issue board — each card holds live PTY-backed terminals, its own git worktree, and the diff its agents produced — with per-issue worktree setup and teardown, a built-in MCP server so agents can read the board and drive each other's sessions, and Claude Code plugin marketplace entries for driving ...

(captured site page body (agents/lanes.md), not a verified repo-code finding)
Lanes Desktop is the flagship product of lanes.sh, a family of agent tooling from a small company that also ships Lanes Link (an open-source MCP endpoint between agents and your accounts), Lanes Forms, and Lanes Compute. Its pitch is that agents got good at writing code while nothing got good at keeping track of them: five agents across eight terminal tabs, one waiting for input, two quietly doing the same work. The app answers with an issue board where each card is a task holding real PTY-backed terminal sessions — a plan-mode run plus the implementation runs it spawned — its own git worktree with generated branch names, setup/teardown scripts, and auto-cleanup, and the diff those agents produced, so you can review, commit, publish, or open a PR without leaving the window. Claude Code and OpenAI Codex are supported natively: Lanes detects them on PATH, reads their session state from what the CLI writes to disk, and resumes their sessions; anything else runs as a plain shell session. A Gateway research preview points a session at Ollama, LM Studio, vLLM, OpenRouter, or z.ai by setting ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/lanes.md)
