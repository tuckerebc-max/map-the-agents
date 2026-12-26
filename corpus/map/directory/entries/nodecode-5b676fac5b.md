# Nodecode (`nodecode`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: nodecode-ai
- License: MIT
- Language: Common Lisp
- Interface: platforms=CLI; install=curl -fsSL https://nodecode.ai/install.sh | sh (Linux/macOS); irm https://nodecode.ai/install.ps1 | iex (Windows); then run nodecode — or build from source with SBCL, Quicklisp, git, python3, and just (just release)
- Model providers: Any provider speaking one of four wire dialects (openai-completions, openai-responses, anthropic, google) via the models.dev catalog, including local servers through base_url; Foresight Labs also sells hosted models (Cyber v1, Decide v1, Image v1) by top-up tokens
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: False (reported)

Repository map entry: [nodecode-ai/nodecode](../../repos/nodecode-ai/nodecode.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A self-rewriting agent that runs as one live SBCL process: the model's single tool is eval, so it writes, runs, and permanently keeps the Lisp it needs (new tools become definitions committed one file each with git and loaded at every start), edits its own context with whole-turn recall rather than summaries, and installs most updates into the running program ...

(captured site page body (agents/nodecode.md), not a verified repo-code finding)
Nodecode treats the agent as a living program rather than a loop over a chat: it boots one SBCL Common Lisp process that shells attach to, and the model's only tool is eval — whatever Lisp it defines runs immediately and is kept, one file per definition, committed with git and reloaded at startup, so a session that teaches itself to read PDFs still has the ability tomorrow. Context is handled the same way: the agent decides what stays and what goes, and nothing let go is lost — any old turn is readable back word for word with recall-entry. The same organism reaches every client: a gateway serves the terminal, a browser tab, a phone, bots in Discord, Telegram, and Slack, and an RPC interface, and it grows through cells — installable folders that add tools, chat rooms, providers, MCP servers, or scheduled prompts. Foresight Labs, its Dutch maker, publishes the hosted Cyber/Decide/Image models that fund development, while the agent itself is MIT and runs on any provider key or local server. It ships no sandbox — eval and shell run with the user's ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/nodecode.md)
