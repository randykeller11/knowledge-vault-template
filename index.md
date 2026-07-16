# index.md — Vault manifest (READ FIRST)

This is the progressive-disclosure router: one line per file — path · summary · tags.
Read this, pick the note(s) you need, then fetch just those with `get_note`.
**Don't load the whole vault.**

Keep this file current as you add notes — the MCP's `get_index` returns it verbatim,
so it's the map every agent reads before touching anything else. See `HOUSEKEEPING.md`
for the rules that keep it accurate.

---

## Root
- `CLAUDE.md` — front door + how the vault is organized; read on entry. `tags: routing, core`
- `index.md` — this manifest. `tags: routing, core`
- `ONBOARDING.md` — first-run setup: define your domains. **Read this on a fresh vault.** `tags: onboarding, core`
- `HOUSEKEEPING.md` — good-housekeeping rules + the cleanup pass. `tags: maintenance, core`

## raw/ — capture inbox
- `raw/README.md` — dumps land here untouched, promoted into domains later. `tags: raw, ingest`

## Domains
Domains **are** the top-level folders — create a folder and it's a domain (no server
config). Each holds `strategy.md` (the why), `playbook.md` (the how), an append-only
`log.md`, and optionally `contacts.md`.

The folders below are **examples** — replace them with your own areas (see `ONBOARDING.md`).

- `work/` — `tags: domain, example`
- `projects/` — `tags: domain, example`
- `finance/` — `tags: domain, example`
- `health/` — `tags: domain, example`
- `home/` — `tags: domain, example`
- `learning/` — `tags: domain, example`
