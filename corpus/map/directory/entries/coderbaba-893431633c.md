# CoderBaba (`coderbaba`)

[Back to directory index](../index.md)

Directory membership: published+pages.

- Category: agent
- Provider/maker: CoderBaba-si
- License: MIT
- Language: TypeScript
- Interface: platforms=CLI; install=npx coderbaba (or npm install -g coderbaba); requires Node.js 20+
- Model providers: Hosted open models via CoderBaba's free cloud (Fast = Cohere North Mini Code, Smart = Qwen3-Coder-Next, both through OpenRouter with data collection denied); optional OpenRouter key for direct calls
- Feature flags (directory-reported):
  - mcp_support: False (reported)
  - plugin_support: False (reported)
  - claude_code_plugin: unknown (unknown)
  - subagents: False (reported)
  - hooks: False (reported)
  - plan_mode: True (reported)

Repository map entry: [coderbaba-si/coderbaba](../../repos/coderbaba-si/coderbaba.md) (source: page, field: `source_code_url`).

## Description

Highlight (site page `what_makes_it_special`): A free terminal coding agent that closes its own loop after every edit — running the project's type checks, lint, and audits, starting the dev server, and testing pages in headless Chrome — and folds in /security and /seo project scanners plus /undo checkpoints that work without git.

(captured site page body (agents/coderbaba.md), not a verified repo-code finding)
CoderBaba is aimed at beginners, students, and developers who want a terminal agent that runs and verifies the app rather than only writing code: you describe a task in plain English and it reads the project, writes a todo list, edits files with targeted changes, installs dependencies, and starts the dev server. After every edit it runs the project's own checks — TypeScript and ESLint, Django's manage.py check, dependency audits — and fixes what they report, up to two rounds; when a page is running it opens it in headless Chrome to catch console errors, crashes, and failed requests that curl cannot see. Its agent loop lives in a UI-free core package with file, shell, browser, and URL tools behind an injected permission callback, so the CLI asks before every edit or command and /undo reverts any turn from per-file checkpoints. Beyond coding, /security maps the app and writes a reproducible SECURITY_REPORT.md of real breach classes (IDOR, injection, XSS, plaintext secrets), and /seo audits search engines, AI-answer visibility, speed, and WCAG 2.2 AA accessibility. Model access is through CoderBaba's free cloud on open models (1,000 free tasks per device, more with a free email login), with an optional OpenRouter key for direct calls.
Sources: [published index (sha256:dbc3ded38a45)](https://alltheagents.org/agents.json); [site page @ 59c63290fc63](https://github.com/prime-radiant-inc/alltheagents.org/blob/59c63290fc6391f18c769634a4982f7f5e63fe99/agents/coderbaba.md)
