# index.md — Vault manifest (READ FIRST)

This is the progressive-disclosure router: one line per file — path · summary · tags.
Read this, pick the note(s) you need, then fetch just those with `get_note`.
**Don't load the whole vault.**

Keep this file current as you add notes — the MCP's `get_index` returns it verbatim,
so it's the map every agent reads before touching anything else.

---

## Root
- `CLAUDE.md` — front door + how the vault is organized; read on entry. `tags: routing, core`
- `index.md` — this manifest. `tags: routing, core`

## raw/ — capture inbox
- `raw/README.md` — dumps land here untouched, promoted into domains later. `tags: raw, ingest`

## Domains
Each domain folder holds `strategy.md` (the why), `playbook.md` (the how), and an
append-only `log.md` (dated entries). Configured via `VAULT_DOMAINS` on the MCP server.

- `work/` — `tags: domain`
- `projects/` — `tags: domain`
- `finance/` — `tags: domain`
- `health/` — `tags: domain`
- `home/` — `tags: domain`
- `learning/` — `tags: domain`
