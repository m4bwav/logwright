# Agent session telemetry

`lgw.py agent` reads Claude Code transcripts under `~/.claude/projects/<slug>/<session>.jsonl` and `<session>/subagents/*.jsonl`.

- One API response is split over several lines, one per content block, each carrying the same `usage`. Count it once per `requestId` (fall back to `message.id`), with the largest value of each field: subagent transcripts written before Claude Code 2.1.307 hold a running `output_tokens` count, small on the first line.
- Subagent transcripts often hold a third or more of the cost. Always include them, with workflow agents in `subagents/workflows/<run>/`.
- `requests_without_final_usage` counts responses with no `stop_reason`. Claude Code from about 2.1.281 to 2.1.306 often never wrote the final count for subagents, so when it is high, call the output tokens a lower bound.
- Token counts from text length are estimates; use them to rank, not to bill.
- Split interactive sessions from headless `claude -p` eval runs by cwd before drawing conclusions.
- Windows transcript paths can pass 260 characters; the script opens them long-path safe.

## OpenTelemetry to a local file (no Docker)

Claude Code exports metrics and events when `CLAUDE_CODE_ENABLE_TELEMETRY=1` and an exporter is set. `OTEL_METRICS_EXPORTER=console` and `OTEL_LOGS_EXPORTER=console` print to the console; redirect a headless run's output to a file to keep them. A collector writing JSONL needs the OpenTelemetry Collector's file exporter. Setting these variables in a settings file is a setting outside a repository: the owner switches it on, in user or managed settings. Claude Code ignores exporter settings in a repository's `.claude/settings.json`.

Neighbours: `npx ccusage daily` for spend per day (since 20.1.0 it sends a daily anonymous ping after a first-run notice; `DO_NOT_TRACK=1` stops it), tokenwright `tw.py` for sinks, context-health for live context.
