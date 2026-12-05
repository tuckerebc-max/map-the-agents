# Corgi (`corgi`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: tals
- License: MIT
- Language: TypeScript
- Interface: platforms=CLI; install=curl -fsSL https://corgi.computer/install.sh | bash (macOS Apple Silicon; Linux amd64/arm64)
- Model providers: Claude Code, Codex, Pi, OpenCode, and Oh My Pi run in its panes with their own accounts and providers; Corgi auto-detects them and surfaces status, tokens, and rate limits
- Feature flags (directory-reported):
  - mcp_support: unknown (unknown)
  - plugin_support: unknown (unknown)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: unknown (unknown)

Repository map entry: [tals/corgi](../../repos/tals/corgi.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A Ghostty-powered terminal multiplexer built agent-first: it detects Claude Code, Codex, Pi, OpenCode, and Oh My Pi in any pane, installs their hooks (or a Pi extension) to track status, activity summaries, subagents, tokens, and rate limits, and adds worktree-linked agents, session fork/resume, a Reviewer agent for diffs, headless 'Ask Corgi', and full scripting (corgi list/message/pane read --json) for driving ...

(captured site page body (agents/corgi.md), not a verified repo-code finding)
Corgi began as its author's daily driver replacement for tmux while managing a growing stable of coding agents, and it is now a polished terminal multiplexer in the lineage of herdr (its stated inspiration, whose workspaces it can import, handoff included). Workspaces hold folders, tabs, and split panes; agents started in them are auto-detected per CLI, and Corgi installs Claude Code/Codex hooks or a Pi extension so the sidebar reports working/needs-you/done states, activity summaries, subagent activity, and token and rate-limit usage, with multiple accounts per agent and one-key jumps to the next agent that needs attention. Linked git worktrees group agents sharing a repo, a Reviewer agent can be started on any worktree's changes, 'Ask Corgi' runs an agent headlessly over the current workspace, and everything is scriptable over a JSON CLI so other agents can drive panes too. After a crash or reboot, recorded agent sessions come back dormant and resume on focus. It is built with Bun and a pinned Zig toolchain on top of Ghostty's terminal core and pi-tui, ships for macOS and Linux in five languages, and is aimed at developers running several coding agents who want terminal-native control rather than a browser dashboard.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/corgi.md)
