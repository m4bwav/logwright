# Changelog

Related: [SKILL.md](skills/logwright/SKILL.md), [LEARNINGS.md](LEARNINGS.md), [TESTS.md](TESTS.md).

## 0.2.1 (2026-12-22)

- `--help` explains `doctor`. A test fails when a command has no such line. Reason: `--help` is what an agent reads first, and it printed bare names there, so what a command does had to be guessed or read from the source.

## 0.2.0 (2026-12-21)

- `agent` keeps the largest usage per response instead of the first record, reads workflow agents under `subagents/workflows/`, and reports `requests_without_final_usage`. Reason: subagent output tokens were under-counted on transcripts from before Claude Code 2.1.307, and workflow agents were missed (R-20261221-1).
- references: Unity 6.5 editor log location (R-20261221-2); ccusage's daily ping and how to stop it, Unity's own telemetry skill (R-20261221-3); OpenTelemetry settings scope, COPPA's internal-operations exception (R-20261221-4).
- RESEARCH.md: search plan in four tracks, entries in the evergreen format.
- RESEARCH.md R-20261130-1: numeric provenance of agent-written findings reports, recorded as a backlog seed. Reason: harvest item co-story-provenance.
- `query` reads teaching-beat events (`beat.start`, `beat.complete`) and ranks beats by struggle rate, then drop-off, with a derived `struggled` flag and `--struggle-deaths`/`--struggle-secs`. Schema documents the beat event plan. Reason: onboarding funnels show where new players get stuck, a gap the level-based balance signals did not cover.

## 0.1.0 (2026-11-19)

- First build: hub skill, `lgw.py` (schema, read, query, agent, privacy, doctor), references (schema, four engine snippets, readers, privacy, agent, neighbours), 13 unit tests, eval cases with a bare baseline. Rules enter only where the baseline failed: include subagents, child mode never networks, propose and never write a ledger, reuse neighbours.
