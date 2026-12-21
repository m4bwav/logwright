# Research

Findings that back [SKILL.md](skills/logwright/SKILL.md). Changes are in [CHANGELOG.md](CHANGELOG.md), lessons in [LEARNINGS.md](LEARNINGS.md), test runs in [TESTS.md](TESTS.md). Prior art and sources: [ai-docs/notes/prior-art.md](ai-docs/notes/prior-art.md). Design: [ai-docs/plans/design.md](ai-docs/plans/design.md).

## Search plan

Every refresh runs at least one query per track, scoped to the time since the last check.

Subject:

- Claude Code: the monitoring page (OpenTelemetry variables, event names), CHANGELOG.md for `transcript|jsonl|otel|usage`, and `anthropics/claude-code` issues about transcript usage
- Unity "Log files reference" for the current and previous 6.x (Player.log, Editor.log, crash folder)
- Roblox AnalyticsService and LogService; Minecraft Bedrock Script API console and BDS logging
- FTC: Federal Register API, `conditions[agencies][]=federal-trade-commission`, term "children's online privacy"; Steam privacy policy rules

Tooling:

- `ccusage/ccusage` releases and docs/guide (commands, telemetry); GlitchTip releases (gitlab.com/glitchtip/glitchtip-backend); Sentry MCP
- skills.sh search for game telemetry, crash reporter, claude code telemetry; `Unity-Technologies/skills`; MCP registry, one word at a time

Practice:

- hn.algolia.com `search_by_date` for claude code transcript, game telemetry
- Forums: discussions.unity.com, devforum.roblox.com

Testing:

- ccusage `fix` entries for the claude adapter: each one is a transcript shape `lgw.py agent` may also misread

## Findings

### R-20261221-1 · 2026-12-21 · Subagent transcripts carried running token counts, and workflow agents sit one folder deeper
- Summary: before Claude Code 2.1.307 the records of one subagent response carried different `output_tokens`: the first showed a few tokens, the last the real total, and from about 2.1.281 the final record was often never written (`stop_reason` null). Workflow agents are in `subagents/workflows/<run>/agent-*.jsonl`. One reporter saw a $322 session counted as $22 from the two causes together. `lgw.py agent` had both faults: it kept the first record and did not look in subfolders. Both are fixed, and responses with no final record are now counted in the output. On a current session (2.1.35x) old and new code gave the same totals.
- Track: subject
- Sources: https://github.com/anthropics/claude-code/issues/93620, https://github.com/anthropics/claude-code/issues/100381, https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- Magnitude: 0.6
- Applied: scripts/lgw.py, references/agent.md, LEARNINGS L-001

### R-20261221-2 · 2026-12-21 · Unity 6.5 moved the editor log into the project
- Summary: the 6.4 page gives only the global Editor.log. The 6.5 and 6.6 pages give `<project>/Logs/Editor.log` with a global log behind `-useGlobalLog` or a preference. readers.md said this of all of Unity 6. Player.log paths are unchanged; the page does not mention Player-prev.log.
- Track: subject
- Sources: https://docs.unity3d.com/6000.4/Documentation/Manual/log-files.html, https://docs.unity.com/en-us/engine/6000.6/manual/get-started/project-configuration/log-files
- Magnitude: 0.3
- Applied: references/readers.md

### R-20261221-3 · 2026-12-21 · ccusage sends a daily ping; Unity has its own telemetry skill
- Summary: ccusage moved to github.com/ccusage/ccusage. Since 20.1.0 (2026-11-23) official releases send at most one ping a day (version, OS, first command, random installation ID) after a first-run notice; `DO_NOT_TRACK=1` or `CCUSAGE_TELEMETRY_DISABLED=1` stops it. `daily` is still a command and is now the default. Unity's official `instrument-game-telemetry` skill wires the experimental Insights Events package, a hosted route that does not replace local JSONL. GlitchTip is at 7.0.2.
- Track: tooling
- Sources: https://github.com/ccusage/ccusage/blob/main/docs/guide/environment-variables.md, https://github.com/ccusage/ccusage/issues/2524, https://github.com/Unity-Technologies/skills/tree/main/skills/instrument-game-telemetry, https://gitlab.com/glitchtip/glitchtip-backend/-/releases
- Magnitude: 0.3
- Applied: references/agent.md, references/neighbours.md

### R-20261221-4 · 2026-12-21 · Claude Code OpenTelemetry variables and COPPA text re-read
- Summary: the enable and exporter variables stand. `OTEL_*` exporter settings in a repository's `.claude/settings.json` are ignored, so only the user's or managed settings can switch export on. COPPA: the amended rule is effective 2025-06-23 with compliance due 2026-04-22. A persistent identifier (cookie number, IP address, device serial or unique device ID) is still personal information; one used only for internal operations needs no consent, but the online notice must name those operations (312.4(d)(3), 312.5(c)(7)). The Federal Register has no later change to the rule.
- Track: subject
- Sources: https://code.claude.com/docs/en/monitoring-usage, https://www.govinfo.gov/content/pkg/FR-2025-04-22/html/2025-05904.htm
- Magnitude: 0.2
- Applied: references/agent.md, references/privacy.md

### R-20261221-5 · 2026-12-21 · Quiet: practice and testing
- Summary: no Hacker News thread on game telemetry; one post on collecting agent transcripts through OpenTelemetry (quesma.com, not read). No new local-first log reader for games in the skills and MCP directories. Roblox and Bedrock logging were not re-checked this time.
- Track: practice
- Sources: https://hn.algolia.com/api/v1/search_by_date?query=claude+code+transcript, https://skills.sh/api/search?q=game+telemetry
- Magnitude: 0
- Applied: none

### R-20261130-1 · 2026-11-30 · Numbers in agent-written findings reports
- Summary: (harvest co-story-provenance) a findings
  report written by an agent can carry numbers the log never had. A zero-model check that looks up every number in
  the report's prose in the source data (verified, rounded or derived, unsupported, no-number) caught a planted
  figure in 172 of 180 harvest notes (harvestwright 0.23.0, `hw.py claims`). Backlog: a `query --md` report
  could run the same lookup against its own JSON before it is shown, so error counts and quit points quoted in a
  report always trace to `query` output. Not built yet: today the Markdown is rendered from the JSON, so numbers
  only drift when an agent rewrites the report by hand.
- Track: testing
- Sources: https://github.com/career-ops-hq/career-ops (story-provenance-check.mjs, MIT)
- Magnitude: 0.1
- Applied: none (backlog)
