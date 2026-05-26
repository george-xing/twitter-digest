# CLAUDE.md

This repo is a public extraction of a personal X/Twitter digest setup. It is intentionally small: bash wrappers, launchd plists, Claude skills, and a few DOM extraction helpers.

There is no build step. Treat the code as macOS automation glue:

- `bin/twitter-fire.sh` is the entrypoint. It preps the environment, takes a lock, runs `bin/twitter-prefire.sh`, then calls `claude -p` against a named skill.
- `bin/twitter-prefire.sh` keeps the persistent bot Chrome usable before each scrape.
- `.claude/skills/twitter-digest/SKILL.md` contains the actual digest workflow.
- `bin/lib/*.sh` are shared extraction and Telegram helpers.
- `Library/LaunchAgents/*.plist` are examples. Replace `/Users/YOUR_USER` and `com.example.*` before loading them.

State lives under `~/.claude/skills/<skill>/state/` and must remain untracked. The repo `.gitignore` covers `**/state/`, `.env`, logs, and common local artifacts.

Prefer small, operationally conservative edits. Most failures are environment/auth/visibility problems, not code problems; check the relevant skill runbook before changing behavior.
