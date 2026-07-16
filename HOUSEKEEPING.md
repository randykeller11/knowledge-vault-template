# HOUSEKEEPING — keeping the vault clean

Good-housekeeping rules for this vault. Read this before reorganizing, and run the
**cleanup pass** below whenever the structure feels drifty. The whole value of the
vault is that it stays easy to route — one clear place for everything.

## The canonical structure
```
index.md            # the manifest — one line per file. READ FIRST, keep current.
CLAUDE.md           # front door / operating rules
HOUSEKEEPING.md     # this file
ONBOARDING.md       # first-run setup (define your domains)
raw/                # capture inbox — dumps land here untouched, promoted later
<domain>/           # one folder per life/work area (domains ARE folders)
  strategy.md       # the WHY — purpose, goals, direction
  playbook.md       # the HOW — SOPs, checklists, decision rules
  log.md            # append-only dated entries (written by append_log)
  contacts.md       # (optional) key people/orgs for this domain
  <notes>.md        # topic notes, one subject per file
```

## Rules
1. **Every note lives under a domain or `raw/`.** Nothing loose at the root except the
   operating docs above. If it doesn't fit a domain, it's a sign you need a new domain
   (see ONBOARDING) — don't dump it at the root.
2. **Domains are folders.** To add one, create `<domain>/strategy.md`. To retire one,
   move its notes elsewhere and delete the folder. No server config to change.
3. **Keep `index.md` current.** Any time you add, move, or delete a note, update its line
   in `index.md`. A stale manifest is the #1 cause of a messy vault — the agent routes
   off it. One line per file: `path — one-line summary. tags: ...`.
4. **One subject per file.** Split a note that's grown into three topics; merge two stubs
   that are really one thing. Descriptive `kebab-case.md` names.
5. **Logs are append-only.** Use `append_log` — never hand-edit past dated entries.
   Durable strategy/plan changes go in `strategy.md`/`playbook.md`, not the log.
6. **Promote `raw/` promptly.** Raw captures are temporary. File each into a domain (and
   update `index.md`), then delete it from `raw/`. `raw/` should trend toward empty.
7. **No secrets.** Never store tokens, passwords, or keys in any note.
8. **No duplicate domains.** `finance` and `money` and `budget` should be ONE domain.
   Check `list_tree` before creating.

## Cleanup pass (run periodically)
A quick audit to catch drift. `list_tree` (no prefix) gives you the whole picture.

- [ ] **Every domain has the core three:** `strategy.md`, `playbook.md`, `log.md`.
      Missing one → create a stub so `get_domain` returns cleanly.
- [ ] **No stray top-level folders** that aren't real domains (or the known non-domain
      dirs: `raw`). Fold or rename them.
- [ ] **No near-duplicate domains** (see rule 8) — merge them.
- [ ] **`index.md` matches reality:** every file has a line; every line points at a real
      file; summaries still accurate. Rebuild the section if it drifted.
- [ ] **`raw/` isn't piling up** — promote or delete stale captures.
- [ ] **No orphaned notes** — a note nothing links to and no domain claims. File or drop it.
- [ ] **Names are consistent** — kebab-case, dated notes as `YYYY-MM-DD-topic.md`.

Report what you changed in the relevant domain's `log.md`, or (for cross-vault cleanups)
note it and tell the user.
