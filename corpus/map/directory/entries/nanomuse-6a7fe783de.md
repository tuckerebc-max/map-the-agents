# nanoMuse (`nanomuse`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: nano-muse
- License: GPL-3.0
- Language: Swift
- Interface: platforms=Autonomous, CLI, Desktop, Web; install=Platform installers from GitHub Releases or nanomuse.cn/dl: Android 8.0+ arm64 .apk, iPhone/iPad via TestFlight, macOS 12+ .dmg, Windows 10+ .exe, Linux x64 AppImage/.deb/.tar.gz, Docker (bash scripts/self-host.sh --local) for a self-hosted relay or web app
- Model providers: The community relay's free allowance, your own key at 28 providers (Alibaba Bailian, DeepSeek, Kimi/Moonshot, Zhipu GLM, SiliconFlow, Volcengine Ark, MiniMax, OpenRouter, OpenAI, Anthropic Claude, Google Gemini, xAI Grok, Groq, Mistral, Ollama/LM Studio/vLLM local, and more), or plans you already pay for (ChatGPT, Claude, Kimi)
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: unknown (unknown)
  - plan_mode: True (reported)

Repository map entry: [nano-muse/nanomuse](../../repos/nano-muse/nanomuse.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): An open-source personal agent (GPL-3.0) that runs on your own devices instead of a vendor's cloud: the phone app embeds an Alpine Linux sandbox with a shell, browser, and MCP; the desktop app is nanoMuse as plugins on the DeepSeek Harness coding agent (dsh), gaining its tools, skills, plan mode, and sub-agents; and devices meet on a self-hostable relay, cross-delegating ...

(captured site page body (agents/nanomuse.md), not a verified repo-code finding)
nanoMuse is a community project (Zhejiang University authors; arXiv 2610.08699) building an open-source counterpart to Meta's Muse: one named, faced agent that does things rather than answering questions, keeps working while the app is closed, remembers you, and stops to ask before anything it cannot undo. Each device runs its own agent: the Android app embeds an Alpine Linux environment (proot) with a shell, a browser, and MCP, built on OpenMinis; the desktop app is now nanoMuse as a plugin bundle on DeepSeek Harness (dsh) — the MIT-licensed coding agent harness supplies the agent loop, tools, skills, goals, plan mode, compaction, delegation, and MCP client, with nanoMuse's account, persona, Sentinel approvals, hands (screen operation via a UI-TARS-derived operator), and cross-device Reach added as plugins — and the Python runtime remains for the phone, the browser demo, and self-hosting. A \`coding_agents\` tool also steers Cursor, Codex, Claude Code, and dsh sessions found on any computer of the account. Devices sign in to a relay that carries only conversation text ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/nanomuse.md)
