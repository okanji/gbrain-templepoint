# temple-point-brain

The shared knowledge brain for the Temple Point Resort openclaw fleet.

This repository is the **markdown source of truth** for the gbrain knowledge
graph powering all 17 agents at `~/.openclaw/`. Pages here are kept in sync
(both directions) with a Supabase Postgres + pgvector index via `gbrain sync`.

- Agents read via `gbrain query`, `gbrain get`, `gbrain graph-query`.
- Agents write via `gbrain put` (skill-driven; signal-detector, brain-ops, enrich).
- Humans always win — edit any markdown file and `gbrain sync` picks it up.

## Layout

| Directory | What lives here |
|---|---|
| `properties/` | The hotel and its sub-venues (Temple Point, LichtHaus, CreekHaus Spa, etc.) |
| `guests/` | One page per repeat / VIP guest |
| `staff/` | One page per team member |
| `suppliers/` | One page per vendor / supplier / channel partner |
| `bookings/` | Significant bookings (group blocks, weddings, MICE) |
| `incidents/` | Operational incidents, complaints, near-misses |
| `events/` | Weddings, conferences, festivals, pop-ups |
| `decisions/` | Cross-agent decisions worth persisting |
| `concepts/` | SOPs, policies, frameworks, runbooks |
| `agents/` | Per-agent operational notes (mirrors workspace-* MEMORY.md) |
| `meetings/` | Meeting transcripts (when ingested) |

## Filing rules

See `_brain-filing-rules.md` and `_brain-filing-rules.json` for the canonical
rules. The PRIMARY SUBJECT determines the directory, never the format or
source skill.

## Setup history

- 2026-05-02 — Initial scaffold (Stage 0 of the gbrain integration plan)

## Operational notes

- Engine: Supabase Postgres + pgvector, region `eu-west-3` (Paris)
- Local repo: `/home/ubuntu/temple-point-brain/`
- Remote: `https://github.com/okanji/gbrain-templepoint.git`
- Credentials: `/home/ubuntu/.openclaw/credentials/gbrain.env` (mode 600, NOT in git)
- gbrain CLI: `/home/ubuntu/.bun/bin/gbrain` (v0.25.0+)
