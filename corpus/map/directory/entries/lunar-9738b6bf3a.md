# Lunar (`lunar`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: gszr
- License: MIT
- Language: Rust
- Interface: platforms=CLI; install=brew install --HEAD gszr/taps/lunar (homebrew tap, builds from source), or cargo install --git https://github.com/gszr/lunar
- Model providers: xAI, OpenAI, Anthropic subscriptions via /login; any provider with an API key via Lua config (Chat Completions, OpenAI Responses, and Anthropic Messages formats)
- Feature flags (directory-reported):
  - mcp_support: False (reported)
  - plugin_support: unknown (unknown)
  - claude_code_plugin: unknown (unknown)
  - subagents: False (reported)
  - hooks: unknown (unknown)
  - plan_mode: False (reported)

Repository map entry: [gszr/lunar](../../repos/gszr/lunar.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A deliberately small Rust terminal coding harness — four tools (read, write, edit, run), no approval prompts, no plan modes, no sub-agents — where a Lua guest supplies all model and provider configuration, switchable mid-session without restarts.

(captured site page body (agents/lunar.md), not a verified repo-code finding)
Lunar is an open experimental coding harness by Guilherme Salazar, openly inspired by Pi and built around a two-part design: a Rust host owns the terminal, the model transport, and exactly four tools (read, write, edit, run), while a Lua guest supplies the model and provider configuration — aliases, API formats, context windows, thinking levels, and key commands — with project-level init.lua files overriding the user's, hot-reloadable through /config without a restart. The design philosophy is to keep nothing between you and the model: it deliberately does not impose plan modes, sub-agents, or approval prompts, and tools run without gating (the README says use it only in environments you trust). Missions are its unit of work: readable JSONL transcripts, resumable by name, date, or content, with /btw side questions kept out of the main context. Practical touches include /model for switching between xAI, OpenAI, and Anthropic subscriptions or any API-key provider mid-session, /request to export the next request as a curl command, /context for token-by-token inspection, stacks for naming related repositories so the model knows where to look, and an AGENTS.md/skills convention that loads instructions from disk rather than hiding them in a system prompt. It is early software for macOS and Linux, installed from a Homebrew tap or cargo, and suits developers who want a transparent harness they can configure in a few lines of Lua rather than adopt a workflow.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/lunar.md)
