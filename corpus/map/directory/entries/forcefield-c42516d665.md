# Forcefield (`forcefield`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: fabledruns
- License: Apache-2.0
- Language: Go
- Interface: platforms=CLI; install=curl -fsSL https://raw.githubusercontent.com/fabledruns/forcefield/main/scripts/install.sh | sh (macOS/Linux); irm https://raw.githubusercontent.com/fabledruns/forcefield/main/scripts/install.ps1 | iex (Windows); or go build from source (single static binary, CGO_ENABLED=0)
- Model providers: Ollama, LM Studio, llama.cpp, AMD Lemonade (local); Anthropic, OpenAI, Google Gemini, Google Vertex AI, AWS Bedrock, Azure AI, NVIDIA NIM, Groq, Mistral, Together, OpenRouter, OpenCode (cloud)
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: False (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: False (reported)
  - plan_mode: True (reported)

Repository map entry: [fabledruns/forcefield](../../repos/fabledruns/forcefield.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A local-first runtime that ships as one static Go binary with zero accounts, cloud, or telemetry, and treats runtime invariants as architecture: atomic fsync-renamed session writes, three-state permission gating evaluated before any host action, credential redaction in tool arguments and outputs, and bounded subagent delegation with hard depth/concurrency caps.

(captured site page body (agents/forcefield.md), not a verified repo-code finding)
Forcefield is a single-binary Go runtime that owns the whole multi-turn agent loop — the model streams single turns while the runtime validates permissions, dispatches tools, and hands results back — aimed at developers who want a local-first harness with no accounts and no telemetry, configurable against local inference engines or a dozen-plus cloud providers. Sessions persist project-locally through temp-file, fsync, and atomic rename so an interrupted turn recovers cleanly, shell execution runs natively or inside a pinned WSL distribution on Windows, and a catalog of Markdown skills loads on demand to keep the base prompt small. Seven built-in agent personas (coding, cyber, research, legal, docs, devops, general) filter the tool set per profile, and an optional orchestration mode exposes a delegate tool for bounded child agents. It is an Apache-2.0 project of superprime, under active development, with an unusually deep docs tree that documents its own adversarial testing and audit record.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/forcefield.md)
