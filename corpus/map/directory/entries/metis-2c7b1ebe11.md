# Metis (`metis`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: Wholiver
- License: MIT
- Language: TypeScript
- Interface: platforms=CLI, Desktop; install=Desktop installer from GitHub Releases (.dmg / .exe, Node runtime bundled); npm install -g @wholiver_hu/metis (Node.js 22.19+); Skill mode for other agents: npm install -g metis-skill
- Model providers: Anthropic, OpenAI, DeepSeek, Google Gemini, xAI, Kimi, MiniMax, SiliconFlow, OpenRouter, NVIDIA NIM, Mistral, Groq, Cerebras, and 20+ more by API key; subscription logins for Claude Pro/Max, ChatGPT (Codex), and GitHub Copilot
- Feature flags (directory-reported):
  - mcp_support: False (reported)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: True (reported)
  - plan_mode: True (reported)

Repository map entry: [wholiver/metis](../../repos/wholiver/metis.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): An open-source coding agent that runs standalone as a desktop app or terminal CLI and also installs as a Skill into Codex, OpenCode, or DeepSeek Harness; each project keeps an editable copy of the agent's own workflow graph in .metis/harness.json, and one of five task tiers is picked automatically per task.

(captured site page body (agents/metis.md), not a verified repo-code finding)
Metis set out to lift cheaper models like DeepSeek to frontier-tier coding by shaping the harness rather than the model: work routes through separate planning, implementation, review, and testing roles coordinated from a graph each project can edit, and the whole thing builds on the pi coding agent by Mario Zechner. It ships as a desktop app with chat, routines, and Git views, and as a terminal CLI on npm, with subscription logins (Claude Pro/Max, ChatGPT/Codex, GitHub Copilot) alongside a long list of API-key providers. A bilingual English/Chinese README, a QQ community, and a SiliconFlow inference partnership mark its audience; the author archived the repository in November 2026, so the last release installs and runs but the project no longer evolves.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/metis.md)
