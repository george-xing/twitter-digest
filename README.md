# Twitter Digest

Personal X/Twitter digest automation: a launchd-managed Chrome profile stays signed into X, a scheduled wrapper brings that Chrome to the foreground, and a Claude skill attaches via CDP to read `x.com/home`, summarize selected posts, extract long-form X Articles, and deliver the result to Telegram.

This is not a polished product. It is my personal Mac mini setup extracted into a public repo for a builder post. Expect surgery before it works on your machine.

## What Is Included

- `.claude/skills/twitter-digest/` — the main digest workflow.
- `.claude/skills/twitter-bookmarks/` — optional bookmark digest workflow.
- `bin/twitter-fire.sh` — shared orchestrator for both skills.
- `bin/twitter-prefire.sh` — macOS foregrounding, Chrome health check, and recycle logic.
- `bin/lib/` — tweet/article extraction, Telegram delivery, and URL dedup helpers.
- `Library/LaunchAgents/` — example launchd plists for the persistent Chrome and twice-daily digest timer.

## Prerequisites

- macOS with `launchd`.
- Google Chrome.
- A display surface for the Mac mini. I use a dummy HDMI plug because X scraping depends on a visible rendered window.
- `claude` CLI available at `~/.local/bin/claude` or set `CLAUDE_BIN`.
- `browser-use` CLI available at `~/.local/bin/browser-use` or set `BROWSER_USE_BIN`.
- A Telegram bot token and chat ID.

## Setup Sketch

1. Clone this repo to `~/twitter-digest`.
2. Replace `/Users/YOUR_USER` in `Library/LaunchAgents/*.plist`.
3. Copy or symlink the LaunchAgents into `~/Library/LaunchAgents/`.
4. Install the skills under `~/.claude/skills/` or symlink `.claude/skills/*` there.
5. Put `TELEGRAM_BOT_TOKEN=...` in `~/.claude/channels/telegram/.env`.
6. Export `TELEGRAM_CHAT_ID=...` in the environment used by the wrapper, or bake it into your launchd environment.
7. Start the bot Chrome:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.twitter-bot-chrome.plist
```

8. Sign into X manually in that bot Chrome window.
9. Test without sending Telegram:

```bash
~/twitter-digest/bin/twitter-fire.sh twitter-digest --dry-run
tail -50 ~/Library/Logs/twitter-fire.log
```

## Notes

The state directory is intentionally ignored. Do not commit `~/.claude/skills/*/state/`; it can contain cookies, screenshots, and run history.

The launchd plists are examples, not install scripts. Rename the labels if you want a reverse-DNS identifier that matches your domain.
