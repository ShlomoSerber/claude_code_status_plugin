# claude_code_status_plugin — harness notes

Start with `README.md`. Update it when behaviour changes.

## Facts a new session needs

| Thing | Where / value |
|---|---|
| Purpose | `scripts/statusline.sh`: Claude Code status line with model, 5 hour / Weekly / per-model limits and context size. Split out of the retired `claude_code_handoff_plugin` (handoff skill, hooks and `claude` wrapper removed). |
| Install | Not a plugin component: `statusLine` cannot come from a plugin and `${CLAUDE_PLUGIN_ROOT}` does not expand there. `~/.claude/settings.json` `statusLine.command` points at the script by absolute repo path, so edits apply on the next status line refresh. No version bump, no reinstall. |
| Cache | `~/.cache/claude-status/usage.json`, refreshed by a detached fetch of `/api/oauth/usage` at most every 5 min. The status line itself never touches the network. |
| Consumers | `../claude_code_roadmap_plugin/bin/roadmap` (`handoff_usage()`) reads this cache as its last-resort usage source, still at the old path `~/.cache/claude-handoff/usage.json` until roadmap is updated. Keep the JSON shape (`five_hour`, `seven_day`, `scoped[]` with `percent`, `resets_at`, `name`) stable. |
| Remote | `git@github.com:ShlomoSerber/claude_code_status_plugin.git`, branch `main`. |
| Testing | Pipe a status JSON into the script: `echo '{"model":{"display_name":"X"},"context_window":{"context_window_size":1000000,"current_usage":{"input_tokens":42000}}}' \| scripts/statusline.sh`. |

## Invariants

1. **Fast and never fails.** Runs on every UI update: `set -uo pipefail`, `exit 0` on every path, no network in the foreground.
2. **Nothing project- or company-specific.** Everything comes from stdin JSON, the transcript and the cache.

## Conventions

Bash with python3 for JSON; docs in English, terse; user writes in Spanish (es-AR, voseo) and prefers autonomy: do the work, ask only before destructive or outward-facing actions. Commit and push only when asked.
