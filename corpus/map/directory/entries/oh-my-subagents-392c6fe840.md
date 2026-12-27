# Oh My Subagents (`oh-my-subagents`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: ringlochid
- License: MIT
- Language: Python
- Interface: platforms=CLI, Web; install=pipx install oh-my-subagents, then oms init and oms service install (Python 3.12+; Linux, macOS 13+, Windows 11 x64)
- Model providers: Brings no models: drives the Codex and Claude Code CLIs as Task providers, each with its own accounts and authentication; the separate Operator agent can be either
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: False (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: False (reported)

Repository map entry: [ringlochid/oh-my-subagents](../../repos/ringlochid/oh-my-subagents.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): Turns ad-hoc subagent delegation into durable, accountable teams: delegated Waves, parent waits, child Assignments, and Checkpoints commit to a controller-owned database (SQLite or Postgres), so interrupted runs recover without discarding accepted history, and recursive Manager delegation needs no hidden global polling loop.

(captured site page body (agents/oh-my-subagents.md), not a verified repo-code finding)
Oh My Subagents (OMS), renamed from the earlier Banksia release, addresses the operational fragility of ad-hoc subagent delegation — where a parent spawns children, polls them, and loses the only account of what happened when a terminal closes. It is a standalone Python application: the oms CLI installs a per-user background service (systemd user unit, macOS LaunchAgent, or Windows Scheduled Task) that supervises team runs and serves a local web Console, with a separate conversational Operator agent able to draft workflows and control runs through the same controller-owned operations. Teams are reusable, published trees of named responsibilities shaped visually in Workflow Studio; at run time Managers (Codex or Claude Code members, each launched with the provider's own accounts and auth) decide sequentially, in parallel fan-out, or review-and-repair iterations, while the controller persists waits, waves, and Checkpoints so the parent continues with complete returns even after a provider interruption. Eight provider-neutral starter workflows cover production feature delivery, incident investigation, migration, research briefs, security audits, and competing prototypes. Its users are developers running consequential multi-agent tasks who want one accountable Result from the lead, typed Human Requests instead of chat polling, and recovery that never fabricates completion.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/oh-my-subagents.md)
