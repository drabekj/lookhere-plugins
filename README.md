# LookHere plugins

Plugins for Claude Code, Codex and the ChatGPT desktop app. Your agent records a browser bug repro (video, steps, console, network) and reads repros other people send.

This repo has only the plugin files: two skills and the MCP launcher. The plugin runs the `lookhere` CLI from npm.

1. Install the CLI: `npm install -g @lookhere/cli`
2. Claude Code: `/plugin marketplace add drabekj/lookhere-plugins`, then `/plugin install lookhere@lookhere`
3. Codex: `codex plugin marketplace add drabekj/lookhere-plugins`, then `codex plugin add lookhere@lookhere`

Docs: https://lookhere.dev/docs/ - License: MIT
