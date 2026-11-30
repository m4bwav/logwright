# Research

Prior art and sources: [ai-docs/notes/prior-art.md](ai-docs/notes/prior-art.md). Design: [ai-docs/plans/design.md](ai-docs/plans/design.md).

## Search plan

- Claude Code monitoring docs (OpenTelemetry variables, event names) and transcript format changes.
- ccusage releases.
- Unity Player.log and crash folder locations, Unity Analytics changes.
- Roblox AnalyticsService and LogService API.
- Minecraft Bedrock Script API console and BDS logging.
- FTC COPPA rule updates; Steam privacy policy rules.
- GlitchTip and Sentry SDK self-host changes.

## Findings

- R-20261130-1 (harvest co-story-provenance, career-ops-hq/career-ops story-provenance-check.mjs, MIT): a findings
  report written by an agent can carry numbers the log never had. A zero-model check that looks up every number in
  the report's prose in the source data (verified, rounded or derived, unsupported, no-number) caught a planted
  figure in 172 of 180 harvest notes (harvestwright 0.23.0, `hw.py claims`). Backlog: a `query --md` report
  could run the same lookup against its own JSON before it is shown, so error counts and quit points quoted in a
  report always trace to `query` output. Not built yet: today the Markdown is rendered from the JSON, so numbers
  only drift when an agent rewrites the report by hand.
