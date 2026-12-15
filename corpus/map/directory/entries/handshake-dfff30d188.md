# Handshake (`handshake`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: standing-desks
- License: MIT
- Language: Rust
- Interface: platforms=Desktop; install=brew install --cask standing-desks/tap/handshake (macOS 26+, Apple Silicon); or download the .dmg from the latest release and drag Handshake to Applications
- Model providers: Brings no models: runs the coding-agent CLIs you have installed — Codex, Claude Code, pi, OMP, Antigravity, OpenCode v2, Kiro CLI V3 — each with its own providers and auth
- Feature flags (directory-reported):
  - mcp_support: False (reported)
  - plugin_support: False (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: unknown (unknown)

Repository map entry: [standing-desks/handshake](../../repos/standing-desks/handshake.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A native macOS workspace that coordinates coding agents through visual agent graphs (adversarial implementer/reviewer, coordinator, custom graphs) with per-step traces, cross-agent memory, and an experimental embedded browser agents can control — it runs the harness CLIs you already use and never edits their configs.

(captured site page body (agents/handshake.md), not a verified repo-code finding)
Handshake, renamed from Twine in v0.4.0 (2026-10-25) after a name clash forced the change, is a terminal-first collaboration layer for developers who run several coding agents on one task. A session holds top-level workflow tabs, from a plain terminal or single interactive agent to an Adversarial workflow where an implementer hands its completion to a reviewer who approves it or sends changes back, a Coordinator graph with a planner and two workers, or custom agent graphs edited natively and saved as shareable TOML. Each role is filled by an external harness found on PATH — Codex, Claude Code, pi, OMP, Antigravity, OpenCode, or Kiro CLI — and model choice, provider access, and usage charges stay with each harness's own CLI. The Traces panel records LLM calls and terminal steps per agent with SQLite-backed detail storage, cross-agent memory carries context between agents, and an experimental browser-control mode hands agents a CLI over an embedded WebKit browser (Codex and Claude Code receive it as a session-local MCP tool). It requires macOS 26 or later on Apple Silicon, is usable day to day but carries no stability guarantees yet, and does not run workflows unattended or create worktrees — agents run directly in the open folder.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/handshake.md)
