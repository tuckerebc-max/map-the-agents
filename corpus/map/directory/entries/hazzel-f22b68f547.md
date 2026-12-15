# Hazzel (`hazzel`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: mukundzha
- License: Apache-2.0
- Language: Python
- Interface: platforms=CLI; install=uvx hazzel (try without installing; or pip install hazzel / uv tool install hazzel / pipx install hazzel), then run hazzel in your project
- Model providers: Groq, OpenAI, Anthropic, Mistral, Gemini, DeepSeek, OpenRouter, Ollama
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: False (reported)
  - hooks: False (reported)
  - plan_mode: True (reported)

Repository map entry: [mukundzha/hazzel](../../repos/mukundzha/hazzel.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A terminal coding agent you can read end to end (~10k lines of Python, agent/core.py is the whole loop) that shows every write as an approved diff first and keeps automatic checkpoints, so /undo reverts only the agent's hunks while keeping your own later edits.

(captured site page body (agents/hazzel.md), not a verified repo-code finding)
Hazzel is a deliberately small terminal coding agent by Mukund Jha, built for developers who want to see exactly what is about to happen to their files before it happens. The loop lives in one readable file (src/hazzel/agent/core.py) driving sixteen tools: reads, searches and globs are answered locally with no model round trip, while every write stops at a diff you approve — one decision per turn, never re-prompted — and shell commands are sandboxed to the project root with git reset --hard and clean blocked outright. Writes are checkpointed automatically, so /undo reverts only the agent's hunks and keeps edits you made afterwards, and provider-reported token costs are parsed into real dollars with a live tokens-dollar line and /usage and /budget commands. It extends through a minimal MCP stdio client configured in .hazzel/mcp.json and SKILL.md skills that load on demand, and it runs one-shot in CI via hazzel -p with JSON output and real exit codes. Eight providers work with one environment variable each, including keyless local Ollama. The project is honest about being early-stage — no autonomous PRs, no cloud dashboard, no session sync — and stays small on purpose for users who want an inspectable agent next to their editor rather than a heavy automated one.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/hazzel.md)
