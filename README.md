# claude_code_status_plugin

A status line for Claude Code. It shows the model, your plan limits and the live context size:

```
Opus 5.5 (1M context) · 5 hour 25% (Today 14:00) · Weekly 5% (25/9/26 01:00) · Fable 3% (25/9/26 01:00) · 87k/1.0M 9%
```

- `5 hour` and `Weekly` come from the status JSON Claude Code passes in. That JSON has no limits until the session's first reply, so the status line falls back to the cached values described below.
- Per-model weekly limits (`Fable` above) are not in that JSON. A detached background process fetches `https://api.anthropic.com/api/oauth/usage` with your Claude Code OAuth token at most every 5 minutes and caches the result in `~/.cache/claude-status/usage.json`. The status line only reads the cache, so it never waits on the network.
- Each limit shows when it resets, in local time: `Today HH:MM`, `Tomorrow HH:MM`, else `d/m/yy HH:MM`.
- Limits are green under 50%, yellow to 80%, red above.
- The context count is the last reply's usage, read from the session transcript, so it drops to 0 right after `/clear`. It is green under 60% of the threshold, yellow up to it, red past it (default 150k tokens, the size `/usage` counts as a large session).

## Install

Claude Code plugins cannot set a status line, so this is a plain script. Clone the repo and point `~/.claude/settings.json` at it:

```json
"statusLine": { "type": "command", "command": "\"/path/to/claude_code_status_plugin/scripts/statusline.sh\"", "padding": 0 }
```

Requires `bash` and `python3`.

## Environment

| Variable | Default | Effect |
|---|---|---|
| `STATUSLINE_WARN_TOKENS` | `150000` | Context size that turns the counter red |
| `STATUSLINE_COLOR` | `1` | `0` disables ANSI colors |
| `STATUSLINE_USAGE` | `1` | `0` turns off the background fetch of per-model limits |

## How it works

`statusLine` receives a JSON document on stdin with `model.display_name`, `transcript_path`, `rate_limits.{five_hour,seven_day}` and `context_window.{context_window_size,current_usage}`.

Context = fresh input + cache writes + cache reads of the last main-thread request. The script reads that usage from the tail (512 KB) of `transcript_path`, skipping sidechain entries. `current_usage` is only the fallback: it is `null` right after `/clear` and can lag a turn behind.

Per-model weekly limits exist only in `GET https://api.anthropic.com/api/oauth/usage` (header `anthropic-beta: oauth-2025-04-20`, OAuth token from `~/.claude/.credentials.json`), as `limits[]` entries with `kind: weekly_scoped`. The same response carries `kind: session` and `kind: weekly_all`, cached as the fallback before the first reply. When the cache is older than 5 minutes, the script starts one detached fetch (lock file, stale after 60 s) and prints from the cache it has. A failed fetch keeps the old cache. The script never refreshes tokens. The endpoint is undocumented and may change.

## License

MIT
