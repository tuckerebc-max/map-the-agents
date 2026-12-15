# Halv (`halv`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: halv-ai
- License: Apache-2.0
- Language: Rust
- Interface: platforms=Desktop; install=Download the installer from halv.ai/download/ or the GitHub releases (macOS dmg aarch64/x64, Windows msi, Linux deb/rpm/AppImage); the app updates itself. Build from source with pnpm and the Rust toolchain (pnpm install, pnpm fetch:rtk, pnpm fetch:crux, pnpm build:supervisor, pnpm tauri dev)
- Model providers: delegates to the connected agent CLIs (Claude Code, Codex, Kimi, GLM) on the user's own subscriptions; optional OpenAI API key in native chat mode
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: unknown (unknown)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: False (reported)
  - plan_mode: unknown (unknown)

Repository map entry: [halv-ai/halv](../../repos/halv-ai/halv.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A desktop workspace for Claude Code, Codex, Kimi, and GLM that routes every request through a local Headroom context-compression proxy and shows the estimated dollars saved at API prices, alongside a Crux code index, command-output filtering, a local OS sandbox, per-project approvals, and turn diff/revert.

(captured site page body (agents/halv.md), not a verified repo-code finding)
Halv is a Tauri desktop app (macOS, Windows, Linux) built by Pedro Villaca and a small team around a simple pitch: coding agents are expensive because they ship huge contexts, so it runs a local Headroom proxy between the agents and their providers that compresses prompts and responses, then shows the estimated savings on a live meter. On top of that proxy it gives the agent CLIs it runs — Claude Code, Codex, Kimi, and GLM, on the subscriptions you already pay for — up to 32 panes of native terminals with subagent fan-out, per-project approvals, a local OS sandbox, and turn-level diff and revert. Two more local layers cut context further: Crux, a code index that answers caller/reference/impact questions instead of file-by-file reads (also shipped standalone as an MIT MCP server), and RTK, which filters command output before it reaches the agent. The optional US$10/month Halv Cloud plan runs on the maker's servers: JEV routing that rates each task brief to pick a lane, model, and effort tier, a cross-machine savings dashboard, and automatic rotation across Claude accounts when one plan's usage window fills. Developers who spend on multiple agent subscriptions and want to watch and cut that spend are the ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/halv.md)
