# Mingbird (`mingbird`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: Mingbird
- License: Apache-2.0
- Language: Python
- Interface: platforms=CLI, Desktop; install=Windows: Mingbird-*-EN-Setup.exe from the latest GitHub release; Linux/macOS (experimental): CI-built tarball from Releases, then sh install-unix.sh; from source: pip install -r requirements.txt, then python agent_gui.py (or python ollama_agent.py for CLI)
- Model providers: Ollama (default), any OpenAI-compatible local server (LM Studio, llama.app, llama-server, Jan, vLLM); optional OpenAI-compatible cloud endpoint
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: unknown (unknown)
  - plan_mode: unknown (unknown)

Repository map entry: [mingbird/mingbird-agent](../../repos/mingbird/mingbird-agent.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A local-first harness built for 2-9B models on integrated graphics: it runs the tests itself and feeds exact failures back, auto-backs-up every edit, and intercepts the repeating-command failure mode that stalls small models, so the same 2B model finishes real tasks on an ordinary laptop with zero outbound connections.

(captured site page body (agents/mingbird.md), not a verified repo-code finding)
Mingbird starts from the claim that a 2B local model stalling in a cloud-style agent framework is a harness defect, not a model defect, and builds the harness that compensates for what small models cannot do: it runs tests and feeds back exact file:line failures, backs up every edit, detects and blocks repeated broken commands, and keeps prompt overhead frozen at 1319 estimated tokens so tool schemas fit small contexts. The Python harness drives Ollama or any OpenAI-compatible local server through prompt-model-tool-result cycles, invoking file, shell, and MCP tools itself, with a five-ring safety net around destructive operations and a one-click offline mode that keeps inference and files on the machine with no telemetry. It ships as a Windows desktop client with experimental Linux/macOS builds, a local web UI, and a CLI when run from source, with bilingual English/Chinese UI and bundled local voice input.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/mingbird.md)
