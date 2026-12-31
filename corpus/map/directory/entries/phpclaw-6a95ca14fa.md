# phpClaw (`phpclaw`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent-sdk
- Provider/maker: phpclaw-php
- License: MIT
- Language: PHP
- Interface: platforms=CLI; install=composer require phpclaw/phpclaw (PHP 8.1+, ext-curl/json/mbstring); CMS adapters are ZIP uploads from GitHub Releases; MCP server: composer require phpclaw/phpclaw-mcp
- Model providers: Anthropic, OpenAI, Groq, Gemini, Mistral, DeepSeek, Ollama (auto-detected from env vars), plus any custom OpenAI-compatible endpoint
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: unknown (unknown)
  - hooks: True (reported)
  - plan_mode: unknown (unknown)

Repository map entry: [phpclaw-php/phpclaw-monorepo](../../repos/phpclaw-php/phpclaw-monorepo.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A PHP-native agent engine that ships the whole runtime — ReAct loop, tool registry, swappable memory, 8 default security guards, 44 lifecycle hooks, and 8 framework/CMS adapters — with zero framework dependencies in core.

(captured site page body (agents/phpclaw.md), not a verified repo-code finding)
Every 'AI in PHP' tutorial ends with an HTTP client bolted onto a provider API and a hand-rolled tool-calling loop, so phpClaw ships the runtime instead: a ReAct engine with a hard iteration cap, pluggable tools, pluggable memory drivers, and skills the model loads on demand through a load_skill tool. Developers register the tools their application needs — ShellTool (allowlist-only, with a fixed blocklist), HttpTool (validates resolved IPs against DNS-rebinding), sandboxed FileRead/FileWrite, DatabaseQueryTool, CodeSearchTool — and the agent decides which to call and in what order. Eight framework and CMS adapters (Laravel, Symfony, Drupal, Magento, WordPress, Joomla, OpenCart, PrestaShop) wire the same three-table memory schema into each host's idioms, and Pipeline and Graph classes chain agents into steps that loop, branch, pause for a human, and fan out to workers. The intended users are PHP and Laravel shop developers embedding an agent inside an existing application rather than running one in a terminal, and the bundled MCP server can also expose those tools to Claude Desktop, Claude Code, or Cursor.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/phpclaw.md)
