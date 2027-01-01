# pi pod (`pi-pod`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: pi-pod
- License: AGPL-3.0
- Language: TypeScript
- Interface: platforms=Autonomous, CLI, Web; install=Server: git clone https://github.com/pi-pod/pipod.git && selfhost/upgrade (Docker Compose on a Linux host, 8 GB RAM); then add a user with selfhost/add-user. CLI: npm install -g @pipod/cli (Node 22.19+), pipod login --server \<url\>
- Model providers: Runs the pi coding agent only — every pod runs pi behind a small shim, one version pinned server-side (make bump-pi); pi brings its own providers and sign-ins
- Feature flags (directory-reported):
  - mcp_support: unknown (unknown)
  - plugin_support: unknown (unknown)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: unknown (unknown)
  - plan_mode: unknown (unknown)

Repository map entry: [pi-pod/pipod](../../repos/pi-pod/pipod.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): Self-hosted pod infrastructure for one agent: a Compose-project server (Postgres, Zitadel OIDC, control plane, native sandbox) runs each pi session in its own container on your own hardware, reachable from the pipod CLI or phone apps, with layered org/user/project config, egress allowlists, secrets, init/bake scripts, idle auto-stop, and pods that can launch bounded child pods. A hosted edition at pipod.dev ...

(captured site page body (agents/pi-pod.md), not a verified repo-code finding)
pi pod exists because the pi coding agent is worth running continuously but not worth handing to someone else's cloud: it packages a complete self-hosted stack — a control plane (REST API, session gateway, lifecycle workers, Postgres), a native sandbox service that hosts many isolated pods per host, Zitadel for OIDC identity, and iOS/Android clients — as one Docker Compose project installed and upgraded by a single script. Inside a pod, the server runs pi behind a small shim and clients attach over the gateway, so a session started at a desk continues from a phone; the CLI launches a pod for the current directory, and layered configuration (built-in, org, user, project, with a policy layer of clamps) decides each pod's size, egress allowlist, model, and init scripts. The pi version is a single pin shared by CLI and server so a session never breaks on upgrade. Pods idle-stop on a timer, archive to cold storage, and can launch bounded child pods. The author is an early pi user who built it for running sessions across platforms and teams; the audience is developers and small organizations that ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/pi-pod.md)
