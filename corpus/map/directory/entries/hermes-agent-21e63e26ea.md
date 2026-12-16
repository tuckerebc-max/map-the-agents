# Hermes Agent (`hermes-agent`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: NousResearch
- License: MIT
- Language: Python
- Interface: platforms=Autonomous, CLI, Desktop, Web; install=curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
- Model providers: Nous Portal, OpenRouter, OpenAI, Anthropic, Google, DeepSeek, xAI, Ollama, LM Studio, or any OpenAI-compatible endpoint (40+ providers listed)
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: True (reported)

Repository map entry: [nousresearch/hermes-agent](../../repos/nousresearch/hermes-agent.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A self-improving personal agent whose built-in learning loop turns experience into skills it writes and refines itself, with persistent memory and user modeling across sessions. One instance stays reachable from a terminal, a desktop app, and 21+ messaging platforms while it runs on anything from a $5 VPS to a serverless sandbox.

(captured site page body (agents/hermes-agent.md), not a verified repo-code finding)
Nous Research, the lab behind the open Hermes model family, calls this the most widely used open source agent harness in the world, and positions it as a persistent companion rather than a per-task tool: deployed on a server, it keeps working after you close the terminal. It is a Python harness that owns its own prompt-model-tool loop, with built-in read_file, patch, and terminal tools it can point at a local shell or an isolated backend such as Docker, SSH, Modal, Daytona, or a Vercel sandbox, and a gateway process that exposes the same agent to Telegram, Discord, Slack, WhatsApp, and Signal. A cron scheduler and session heartbeats run reports and automations unattended, isolated subagents parallelize workstreams, and MCP servers plus a Python plugin system extend the toolset. It is aimed at developers who want one always-on agent for coding, research, and automation on their own infrastructure, using whatever model provider they choose; Nous sells Portal subscriptions and cloud hosting for those who would rather not collect API keys themselves.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/hermes-agent.md)
