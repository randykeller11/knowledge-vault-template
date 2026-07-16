# ONBOARDING — set up a fresh vault

This is a **greenfield vault**. The `work/ projects/ finance/ health/ home/ learning/`
folders you see are **examples** — rename, replace, or delete them so the vault reflects
*your* life and work. Domains are just top-level folders; there's no server config to keep
in sync. Follow these steps on first run.

## Step 1 — Decide your domains
Pick the 4–8 areas you actually want to manage. A domain is a durable area of life or
work, not a project or a task. Good domains are things you'd still have in a year:
`work`, a specific business, `finances`, `health`, `home`, `family`, `learning`, a
side venture. Aim for few and clear — you can always add more later.

Ask the user which areas they want if it isn't obvious. Don't invent domains for them.

## Step 2 — Create each domain
For every domain, create its three core files with `write_note` (mode `create`):
- `<domain>/strategy.md` — the WHY: what this area is, goals, direction.
- `<domain>/playbook.md` — the HOW: SOPs, checklists, decision rules, standing context.
- `<domain>/log.md` — leave the `append_log` tool to write dated entries here, or stub it.
- `<domain>/contacts.md` — *(optional)* key people/orgs for this area.

The example folders already have stubs — overwrite them for domains you keep, delete the
folders for domains you don't want.

## Step 3 — Fill in strategy & playbook
Interview the user (or draft from what you know) and write real content into each
`strategy.md` and `playbook.md`. This is what makes `get_domain` useful — an empty domain
is just an empty folder.

## Step 4 — Update `index.md`
Add a line for every note you created. `index.md` is the manifest the agent reads first
(`get_index`); keep it accurate. See HOUSEKEEPING.md for the format and the ongoing rules.

## Step 5 — Daily use
- **Log events** with `append_log(domain, entry)` — it dates and appends to `<domain>/log.md`.
- **Capture fast** into `raw/` with `write_note`, then promote into a domain later.
- **Read efficiently:** `get_index` → `get_note`, or `get_domain` for a whole area, or
  `search_vault` for keywords. Don't load the whole vault.
- **Keep it clean:** run the HOUSEKEEPING cleanup pass now and then.

That's it — once your domains exist and `index.md` is current, the vault is ready.
