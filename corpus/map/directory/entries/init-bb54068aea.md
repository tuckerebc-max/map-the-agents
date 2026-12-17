# INIT (`init`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: nagisanzenin
- License: Apache-2.0
- Language: Rust
- Interface: platforms=CLI; install=curl -fsSL https://github.com/nagisanzenin/INIT-Agent/releases/latest/download/get.sh | sh, then run init-agent (macOS 14+ Apple silicon; Linux x86_64 experimental, needs bubblewrap; the installer includes a Rust toolchain so INIT can rebuild itself)
- Model providers: DeepSeek (live-tested on the release bundle) and OpenAI (qualified live on v0.5.4); experimental: OpenAI-compatible gateways, Anthropic Messages, local model servers, Sign in with ChatGPT (preview); native Gemini/Ollama/Bedrock/Azure/Vertex auth not built
- Feature flags (directory-reported):
  - mcp_support: unknown (unknown)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: unknown (unknown)
  - plan_mode: unknown (unknown)

Repository map entry: [nagisanzenin/init-agent](../../repos/nagisanzenin/init-agent.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A coding agent that can rewrite its own harness while it works — prompts, skills, Wasm tools, and the compiled Rust core itself — gated by build/test/self-map/boot/self-edit checks and hot-swapped into the same conversation, while a separate model-inaccessible Root process holds the keys, signs every change, and can roll the system back.

(captured site page body (agents/init.md), not a verified repo-code finding)
INIT starts from the bitter lesson: hand-built harness structure becomes a ceiling once a model outgrows its designers, so INIT makes its own harness editable by the agent that runs in it. The harness is layered — T0 prompts and skills edit now, T1 tools are Wasm components, and T2 is the compiled Rust core and its loop — and a change to the compiled core goes through four gates: build/tests/clippy, a byte-for-byte self-map regeneration, booting the new binary beside the live one, and proving the new version can still complete a self-edit. Pass them and the new core hot-swaps in at a turn boundary, keeping the same conversation log and most of the prompt cache (87.9% on a measured swap); fail anything and the live body never stopped. The fixed part is the Root, a separate process the agent cannot write: it holds the API keys and adds them to each model call, composes the sandbox the agent runs in (Seatbelt on macOS, bubblewrap on Linux), snapshots the start folder for /undo, watches twelve harm signals, and can roll the whole system back to a known-good version with a signed record. INIT 0.6 is a research preview and says so ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/init.md)
