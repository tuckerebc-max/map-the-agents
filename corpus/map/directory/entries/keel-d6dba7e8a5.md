# keel (`keel`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: daneb
- License: Apache-2.0, MIT (dual)
- Language: Rust
- Interface: platforms=CLI; install=cargo install keel-harness (installs a binary called keel)
- Model providers: agents bring their own providers; keel supplies none (drivers: Claude Code, Codex, Copilot, Kiro, noop)
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: False (reported)
  - hooks: True (reported)
  - plan_mode: False (reported)

Repository map entry: [daneb/keel](../../repos/daneb/keel.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): Makes coding agents prove their work: every approval and gate verdict goes into a hash chain that packs into a tamper-evident evidence bundle anyone can verify offline — and a PR check blocks merges that lack the bundle of a passing run of exactly their content.

(captured site page body (agents/keel.md), not a verified repo-code finding)
keel is built by Dane Balia around a simple claim: AI coding agents should prove their work. You write a spec with testable criteria (EARS-style, one runnable oracle per criterion), approve it, approve the computed plan, and then an agent does the work — keel drives Claude Code, Codex, Copilot or Kiro through a ~40-line driver adapter — while keel's gates judge the result: buildable, bounded, verified against every oracle, reviewed, and decided by a human before anything counts as done. Every verdict lands in an append-only hash chain, one command exports the chain, the spec, the verdicts and the exact diff as a bundle, and keel bundle verify checks every link offline without access to your repo; a GitHub Action (keel cover) then blocks pull requests that do not carry the bundle of a passing run of exactly their content, and a CI runtime can gate the PR inside a locked-down gVisor container instead. keel is explicit that it is a conductor, not an agent loop: no model adapter, no tool registry, no inference — it sits above the harnesses and owns the two things they do not give you, auditable stopping conditions and durable memory across tools, backed by a per-repository store of steering conventions and lessons that projects into each agent's instruction files (CLAUDE.md, AGENTS.md), a tree-sitter symbol index serving seven retrieval queries, and a learning loop that promotes repeated failures into checks. It suits teams who ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/keel.md)
