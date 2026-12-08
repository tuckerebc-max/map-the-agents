# DeepSeekGUI (`deepseekgui`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: See-Sol-Lab
- License: PolyForm-Perimeter-1.0.1
- Language: TypeScript
- Interface: platforms=Desktop; install=Download DeepSeekGUI-Setup-1.2.1.exe from the GitHub releases (Windows 10/11 x64, bundles its runtime, unsigned — verify SHA256 and bypass SmartScreen), or the experimental Linux AppImage (v1.2.1-linux.1); from source with pnpm install && pnpm run build && pnpm run dev:deepseekgui
- Model providers: DeepSeek account sign-in or DeepSeek-compatible API key; custom model providers configurable (upstream DeepSeek Harness owns the model connection)
- Feature flags (directory-reported):
  - mcp_support: unknown (unknown)
  - plugin_support: True (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: unknown (unknown)
  - hooks: unknown (unknown)
  - plan_mode: unknown (unknown)

Repository map entry: [see-sol-lab/deepseekgui](../../repos/see-sol-lab/deepseekgui.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A Windows desktop workbench that wraps DeepSeek's official open-source coding agent (DeepSeek Harness) with project workspaces, a built-in browser and terminal, Changes/Git/worktree views with commit-push-PR tools, and two-layer global/project memory — with the twist that, once DeepSeek shipped its own desktop app, v1.3.x releases became a migration assistant that moves users onto the official desktop plus the maker's DSH QoL ...

(captured site page body (agents/deepseekgui.md), not a verified repo-code finding)
DeepSeekGUI is a third-party local workbench for DeepSeek's coding agent: the upstream DeepSeek Harness (MIT, from deepseek-ai) runs the agent loop — reading code, editing files, running commands, browsing — while this Electron/TypeScript shell adds the desktop experience around it. You sign in with a DeepSeek account or paste a compatible API key, pick a project folder, and work in sessions where a Changes view groups staged, modified, new, and conflicting files, a Git view shows branches, remotes, and this session's commits and PRs, and dedicated Git/PR tools let you request diffs, stage, discard, commit, preview pushes, push, and open PRs from the conversation with result cards. Two memory layers persist collaboration: user-edited global memory in settings and project memory the assistant maintains as a .memory.md file, both recorded into the session context. The app bundles its runtime, manages Harness Homes and profiles, supports compatible plugins, ships Chinese and English interfaces, and keeps credentials, sessions, and memory in a local data directory. In October 2026 the solo maintainer (See-Sol-Lab, Goumang) changed course: DeepSeek's official desktop client had diverged too far to keep re-merging, so v1.3.0 and v1.3.1 are the last whole-app updates and now ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/deepseekgui.md)
