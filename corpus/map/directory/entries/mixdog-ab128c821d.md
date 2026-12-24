# Mixdog (`mixdog`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: tribgames
- License: Apache-2.0
- Language: JavaScript
- Interface: platforms=CLI, Desktop; install=Desktop download from GitHub Releases (Windows .exe, macOS .dmg Apple Silicon/Intel, Linux AppImage/.deb; installers code-signed); or npm install -g mixdog (Node.js 22.19+/24+); then sign in with a ChatGPT, Claude, Grok, or Muse Code account, or paste an API key
- Model providers: Anthropic (API keys or Claude OAuth), OpenAI (API keys or ChatGPT/Codex OAuth), Google Gemini, xAI (Grok OAuth), Muse Code (Meta OAuth), OpenRouter, DeepSeek, OpenCode Go, and a built-in Local Provider (Windows x64 with NVIDIA GPU)
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: False (reported)

Repository map entry: [tribgames/mixdog](../../repos/tribgames/mixdog.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): An open-source desktop coding agent that mixes models by role — a strong lead model plans while cheaper models search, edit, and review in parallel — with an auto-reasoning-effort judge (a 150 MB model running locally on the CPU) that sizes each message and tool step in about 0.1 s, and published Terminal-Bench 2.1 runs reporting large token savings at ...

(captured site page body (agents/mixdog.md), not a verified repo-code finding)
Mixdog is a desktop coding agent built around spending tokens where they matter: a lead model steers each session while cheaper models do the searching, editing, and reviewing, sessions scale from one model to a swarm via orchestration modes (none, focused, balanced, swarm), and every message and tool step is assigned a reasoning effort by a small local judge model, on by default. The workspace around the loop is a full desktop app — editor, terminals, Git and GitHub integration, code graph, language servers — plus bots with their own models and permissions, group rooms where they talk, goals and schedules and webhooks that keep it working unattended, and end-to-end-encrypted continuation from a phone. It verifies its claims in public: Terminal-Bench 2.1 runs against Codex CLI and Claude Code, with every verdict, log, and script published in the repo. Users sign in with a Claude, ChatGPT, Grok, or Muse Code subscription they already have, or paste an API key, or run local models on their own GPU; the Windows app is the primary target, with ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/mixdog.md)
