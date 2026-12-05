# counselors (`counselors`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: aarondfrancis
- License: MIT
- Language: TypeScript
- Interface: platforms=CLI; install=npm install -g counselors (Node 20+); brew install aarondfrancis/homebrew-tap/counselors; or curl -fsSL https://github.com/aarondfrancis/counselors/raw/main/install.sh | bash
- Model providers: Claude Code, OpenAI Codex, Gemini CLI, Amp, or custom CLIs — no direct API calls, each installed CLI brings its own provider
- Feature flags (directory-reported):
  - mcp_support: False (reported)
  - plugin_support: False (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: False (reported)
  - plan_mode: False (reported)

Repository map entry: [aarondfrancis/counselors](../../repos/aarondfrancis/counselors.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): No MCP servers, no direct API integrations, no complex configuration. It just calls your locally installed CLI tools.

(captured site page body (agents/counselors.md), not a verified repo-code finding)
counselors exists to answer a different question from most parallel-agent tools: not how to split work across agents, but what several models think about the same question. It sends one prompt to every configured coding agent at once and collects their independent responses — a council of advisors for reviewing a plan, double-checking a refactor, or comparing approaches before committing to one. The TypeScript CLI wraps the first-party tools already installed on the machine, dispatches prompts in parallel with read-only sandboxing on by default, and writes each agent's response, a run manifest, and a synthesized summary into a structured output directory; a multi-round loop mode feeds earlier rounds' outputs back to every agent so later rounds refine instead of repeat, and a /counselors skill template lets a primary agent such as Claude Code gather context, dispatch, and synthesize without the developer leaving the editor. It is built for developers who already run several agent subscriptions and would rather see where the models disagree than trust one answer.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/counselors.md)
