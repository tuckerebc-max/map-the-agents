# co-sh (`cosh`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: aidreamy
- License: Apache-2.0
- Language: Rust
- Interface: platforms=CLI; install=curl -fsSL https://raw.githubusercontent.com/aidreamy/co-sh/main/download.sh | bash (Linux/macOS; Windows via download.ps1 in PowerShell or Git Bash/WSL), then run cosh
- Model providers: Claude, OpenAI, Gemini, plus OpenAI-compatible providers (Bedrock, Kimi, Groq, OpenRouter, Nvidia, more) and local servers (Ollama, LM Studio, vLLM, llama.cpp)
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: False (reported)

Repository map entry: [aidreamy/co-sh](../../repos/aidreamy/co-sh.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A Rust TUI coding agent whose computer-use tools read and drive graphical applications through the OS accessibility tree instead of screenshot loops, and whose /agents and Manager modes run external harnesses like Claude, Codex and Gemini in split panes under the built-in agent's dispatch.

(captured site page body (agents/cosh.md), not a verified repo-code finding)
co-sh is a general-purpose terminal coding agent written in Rust by Diego Zaluski, positioned as a companion to established agents rather than a replacement. The built-in harness owns the default experience: build, ask and yolo modes drive its own file, search, shell, LSP and web tools, plus computer tools that observe and operate native desktop applications through a structured accessibility-tree representation, falling back to screenshots only when needed. On top of that, a /agents mode runs external harnesses such as Claude, Codex, Gemini and Cline in split panes — each with its own session, model and optional git worktree — with the main agent dispatching tasks and collecting reports, and a Manager mode keeps orchestration over your existing CLIs across multiple small tasks. Providers, models and modes are configured inside the Ratatui TUI rather than in config files, the building blocks ship as reusable crates (cosh-tools, cosh-tui, cosh-sdk, cosh-recall), and the project moved to the aidreamy organization in November 2026 with v0.3.0 out. It suits developers who like trying different agents and combining their strengths in one terminal.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/cosh.md)
