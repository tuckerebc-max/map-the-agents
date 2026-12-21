# Logonomic (`logonomic`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: multiplexer
- Provider/maker: Varinomics
- License: Proprietary
- Language: unknown
- Interface: platforms=Desktop; install=Windows installer (.exe) or portable .zip; Linux .deb, AppImage, or .run installer; macOS portable .zip (preview) — from the downloads page
- Model providers: Brings no models: runs the coding CLIs you already have installed — Codex, Claude Code, Antigravity, Kimi Code, OpenCode, Grok Build, Qwen Code — each keeping its existing accounts, models, and configuration
- Feature flags (directory-reported):
  - mcp_support: False (reported)
  - plugin_support: False (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: True (reported)
  - hooks: False (reported)
  - plan_mode: unknown (unknown)

No repository record: repository source unavailable in this directory capture, not an absence of capability.

## Description

Highlight (site page `what_makes_it_special`): A C++/Qt desktop workspace that groups coding-agent sessions by repository and puts code changes, Git history, and CI results beside each conversation, with commits linked back to the session that made them; a phone Companion mirrors and controls the running sessions, and the Soter crash-recovery process keeps terminals alive when the main window dies.

(captured site page body (agents/logonomic.md), not a verified repo-code finding)
Logonomic is built for developers who run several coding agents across many repositories and lose track of what needs attention. The desktop workspace groups terminal sessions of coding CLIs by repository — Codex, Claude Code, Antigravity, Kimi Code, OpenCode, Grok Build, and Qwen Code, each installed and signed in separately with its own accounts and models — and surrounds them with the repository's Git history, CI results from GitHub and GitLab, and a codebase overview. Agents stamp their commits with a session trailer, so a commit opens the conversation behind it and a session can be resumed; a review pane shows the diff beside the agent conversation that produced it. Coordination goes both ways: 'Continue in' carries a discussion into a different CLI, delegation starts one-shot implementation or read-only-review child sessions in a specified checkout, and peer messages let running sessions report results or ask each other questions. The Android/iOS Companion shows the same live sessions on a phone to answer questions and approve changes, and a separate terminal process (Soter) keeps sessions alive through a main-window crash. Varinomics, a Cyprus company, develops it in C++ with Qt; the application is proprietary with several core components published ...
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/logonomic.md)
