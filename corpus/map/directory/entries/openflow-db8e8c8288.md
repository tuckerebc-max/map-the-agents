# OpenFlow (`openflow`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: SeeRay11
- License: MIT
- Language: TypeScript
- Interface: platforms=Desktop, Web; install=git clone https://github.com/SeeRay11/OpenFlow.git && cd OpenFlow && bun install (needs Bun 1.3+ and Git), then run with bun openflow.ts or the openflow.sh/openflow.ps1 shims; engine on port 4096, canvas on 5174
- Model providers: any provider opencode supports via models.dev (keys connected per provider in the app); opencode zen free-tier models run with no key
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: unknown (unknown)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: unknown (unknown)
  - plan_mode: unknown (unknown)

Repository map entry: [seeray11/openflow](../../repos/seeray11/openflow.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A visual canvas where you drag role cards (planner, architect, coder), wire them into a DAG, and run them as real parallel opencode sessions — with three schedulers (pipeline, swarm, orchestration), a gauntlet mode that loops builders against fresh-context critics until a written bar is cleared, and a deterministic coach that audits how far to trust each run's report.

(captured site page body (agents/openflow.md), not a verified repo-code finding)
OpenFlow is an independent fork of opencode by a solo developer: it keeps upstream's headless engine (\`opencode serve\`) unmodified and adds its own package, a browser canvas served on localhost. You drag role cards onto that canvas and wire a pipeline — planner → architect → coder — and the scheduler turns each card into a real opencode session, dispatching each topological layer through a concurrency pool with a briefing that tells every card what the graph around it looks like and who reads its output. Three schedulers cover different shapes of work: a pipeline runs the DAG in dependency order, a swarm prompts peers over rounds until a synthesizer decides, and an orchestration lets a card hand work to its children (subagents deploying subagents, bounded by graph depth and dispatch counts). A gauntlet toggle on orchestration loops builders against critics that get a fresh session per verdict until the work clears a bar you wrote, with money, wall-clock, and stall bounds. The engine is opencode itself, so models come from whatever provider key you connect — opencode zen's free-tier models run with no credential — and per-node tool allowlists, including project MCP servers, take effect through generated opencode agent ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/openflow.md)
