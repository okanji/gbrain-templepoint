# Brain Filing Rules — Temple Point (Hospitality)

> **MANDATORY** for all skills that write to the Temple Point brain.
> This is the human-readable companion. The machine-readable version
> (`_brain-filing-rules.json`) is what `gbrain check-resolvable` audits against.
> Keep both in sync.

## The Rule

The PRIMARY SUBJECT of the content determines where it goes. Not the format,
not the source, not the skill that's running.

## Decision Protocol

1. Identify the primary subject (a guest? a supplier? an incident? a property?)
2. File in the directory that matches the subject
3. Cross-link from related directories
4. When in doubt: what would you search for to find this page again?

## The Hospitality Directories

| Directory | What lives here | Examples |
|---|---|---|
| `guests/` | One page per named guest (repeat, VIP, anyone you'll see again) | `guests/hans-mueller`, `guests/tanaka-family` |
| `suppliers/` | One page per vendor / supplier / channel partner | `suppliers/coastal-plumbing`, `suppliers/booking-com` |
| `staff/` | One page per Temple Point team member | `staff/john-housekeeping-lead`, `staff/chef-mwangi` |
| `properties/` | The resort + sub-venues | `properties/temple-point`, `properties/lichthaus` |
| `bookings/` | Significant multi-day / multi-guest bookings | `bookings/2026-06-mueller-anniversary` |
| `incidents/` | Operational incidents with a timeline | `incidents/2026-04-30-chiller-failure` |
| `events/` | Scheduled events the resort hosts | `events/kaleidoscope-2025`, `events/festival-of-lights` |
| `decisions/` | Cross-agent decisions worth persisting | `decisions/2026-04-supplier-swap-coastal` |
| `concepts/` | Reusable SOPs, policies, frameworks, runbooks | `concepts/check-in-protocol`, `concepts/dive-safety-runbook` |
| `meetings/` | Meeting transcripts / minutes | `meetings/2026-04-27-dept-heads` |
| `agents/` | Per-agent journals + MEMORY.md mirrors | `agents/maintenance/journal/2026-04-30` |

## Common Misfiling Patterns — DO NOT DO THESE

| Wrong | Right | Why |
|---|---|---|
| Guest complaint → `agents/<dept>/journal/` only | → ALSO `guests/<slug>` and `incidents/<slug>` | Entity propagation is mandatory |
| Supplier rate change → `decisions/` only | → ALSO update `suppliers/<slug>` page | The supplier page is the canonical record |
| Wedding details → `bookings/` only | → ALSO `events/<slug>` if it's a venue-wide event | Entities are multi-faceted |
| Staff training notes → `agents/<dept>/` only | → `concepts/<topic>` if reusable | SOPs live in concepts/ |
| ClickUp task export → `decisions/` | → `sources/clickup-YYYY-MM-DD/` | sources/ is for raw data only |
| OTA data dump → `suppliers/` | → `sources/booking-export-YYYY-MM-DD/` | Raw data, not subject pages |

## What `sources/` Is Actually For

`sources/` is ONLY for:
- Bulk imports (ClickUp exports, Booking.com guest dumps, CSV exports)
- Raw data that feeds multiple brain pages (e.g. a quarterly guest export)
- Periodic snapshots (monthly reservation dumps)

If the content has a clear primary subject (a guest, a supplier, a concept), it does NOT go in sources/. Period.

## Notability Gate

Not everything deserves a brain page. Before creating a new entity page:
- **Guests:** Will they likely return? Are they a high-value or VIP guest? Did they have a memorable interaction?
- **Suppliers:** Are they an active vendor (>1 transaction in the last 90 days)? Strategic partner?
- **Staff:** Are they current team or recent leavers worth tracking?
- **Concepts:** Is this a reusable SOP / policy / framework worth referencing later?
- **When in doubt, DON'T create.** A missing page can be created later. A junk page wastes attention and degrades search quality.

One-off mentions (a single Booking.com inquiry that didn't convert, a delivery driver who came once) do NOT warrant pages. Capture them in the relevant agent's daily journal instead.

## Iron Law: Back-Linking (MANDATORY)

Every mention of a guest, supplier, staff member, property, or other entity with a brain page MUST create a back-link FROM that entity's page TO the page mentioning them. This is bidirectional: the new page links to the entity, AND the entity's page links back.

Format for back-links (append to Timeline or See Also):

```
- **YYYY-MM-DD** | Referenced in [page title](path/to/page.md) — brief context
```

An unlinked mention is a broken brain. The graph is the intelligence.

## Citation Requirements (MANDATORY)

Every fact written to a brain page must carry an inline `[Source: ...]` citation.

Three formats:
- **Direct attribution:** `[Source: User, {context}, YYYY-MM-DD]`
- **Staff observation:** `[Source: <agent>, <staff role / channel>, YYYY-MM-DD]` — e.g. `[Source: housekeeping, room turn-down note, 2026-04-30]`
- **External / API:** `[Source: {provider}, YYYY-MM-DD]` — e.g. `[Source: bookingcom, 2026-04-30]`
- **Synthesis:** `[Source: compiled from {list of sources}]`

Source precedence (highest to lowest):
1. User's direct statements (highest authority)
2. Compiled truth (pre-existing brain synthesis)
3. Timeline entries (raw evidence from staff observations / system events)
4. External sources (OTA data, web search — lowest)

When sources conflict, note the contradiction with both citations. Don't silently pick one.

## Privacy & Access Tiers

Guest PII (full names, contact info, payment data, dietary/medical needs) is sensitive. Default tier:

- **Tier 1 (most sensitive):** guest PII, payment info, audit findings, salary data — DM/direct only, never group channels
- **Tier 2:** financial figures, staff personnel records — controls/finance/management/orchestrator only
- **Tier 3:** operational logs, dept-internal — staff Slack channels OK
- **Tier 4:** marketing-safe — public OK

Each agent's `ACCESS_POLICY.md` (when added) lists which tiers that agent reads/writes. Until then, default to Tier 2 caution: don't paste guest PII into shared Slack channels.

## Raw Source Preservation

Every ingested item should have its raw source preserved for provenance.

**Size routing (automatic via `gbrain files upload-raw`):**
- **< 100 MB text/PDF**: stays in the brain repo (git-tracked) in a `.raw/` sidecar directory alongside the brain page
- **>= 100 MB OR media files** (video, audio, images): uploaded to cloud storage (Supabase Storage, S3, etc.) with a `.redirect.yaml` pointer left in the brain repo

For Temple Point this is mostly relevant for: incident photos, supplier contracts, signed guest waivers, large meeting transcripts.

## Dream-cycle Synthesize / Patterns Directories

If/when `gbrain dream` is enabled (Stage 6 doesn't enable it by default), the synthesize and patterns phases write to a fixed allow-list of paths sourced from `_brain-filing-rules.json`'s `dream_synthesize_paths.globs` array. The Temple Point version is hospitality-tuned:

| Output type | Slug pattern | What goes here |
|---|---|---|
| Pattern | `incidents/patterns/<theme>` | Cross-incident themes detected across ≥3 incidents |
| Synthesized concept | `concepts/synthesized/<topic>` | New SOPs / runbooks the dream cycle compiled from journal entries |
| Synthesized decision | `decisions/synthesized/<topic>` | Decisions extracted from cross-agent activity |
| Per-agent synthesis | `agents/<name>/synthesized/<topic>` | Insights specific to one agent's domain |
| Cycle summary | `dream-cycle-summaries/YYYY-MM-DD` | Index of every page produced by one dream cycle |

If dream cycle isn't running, these directories never get written to.
