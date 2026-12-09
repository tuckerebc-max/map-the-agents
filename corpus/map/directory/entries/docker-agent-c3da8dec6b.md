# Docker Agent (`docker-agent`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: docker
- License: Apache-2.0
- Language: Go
- Interface: platforms=Autonomous, CLI; install=Pre-installed in Docker Desktop 4.63+ (run \`docker agent\`); \`brew install docker-agent\`; \`winget install Docker.Agent\`; or download binaries from GitHub Releases (standalone \`docker-agent\` or symlinked as a \`docker\` CLI plugin)
- Model providers: OpenAI, Anthropic, Google Gemini, AWS Bedrock, Mistral, xAI, and local models through Docker Model Runner (Ollama, vLLM, LocalAI); 30+ more providers documented
- Feature flags (directory-reported):
  - mcp_support: True (reported)
  - plugin_support: False (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: False (reported)

Repository map entry: [docker/docker-agent](../../repos/docker/docker-agent.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): Agents and multi-agent teams are defined in YAML and shared as OCI artifacts through any registry, with built-in tools, MCP servers, cloud or local models, and an optional sandbox mode that runs the agent inside a Docker Sandboxes microVM. It also exposes agents over the Agent Client Protocol for ACP-compatible IDEs and editors.

(captured site page body (agents/docker-agent.md), not a verified repo-code finding)
Docker Agent grew out of Docker Engineering as an open-source, Go-built agent runtime that treats agents the way docker run treats containers: a declarative YAML or HCL file names the model, instructions, and toolsets, and one command runs it. It ships as a docker CLI plugin — pre-installed in Docker Desktop 4.63+, where the same feature had been called cagent in 4.49–4.62 — and standalone via Homebrew, winget, or GitHub binaries. An agent works interactively in a terminal UI or headless in CI, draws on many cloud providers or local models through Docker Model Runner, and can delegate coding to external harnesses such as Claude Code, Codex, or opencode as sub-agents. The project dogfoods itself with its own golang_developer.yaml agent, and it is aimed at developers who want agents in their workflow without glue code.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/docker-agent.md)
