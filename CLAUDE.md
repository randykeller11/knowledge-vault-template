# Vault — front door

A markdown knowledge vault served over MCP. Prose only (strategy, playbooks, dated
logs, promoted brain-dumps). Every write is a git commit.

**Fresh vault?** If the domains are still the example folders (`work`, `projects`, …),
start with **`ONBOARDING.md`** — help the user define their own domains first.

## How to work here
1. **Read `index.md` first** (`get_index`) — the manifest routes you to the right note.
2. Open only what you need (`get_note` / `get_notes`), or traverse with `list_tree`.
3. Use `get_domain` to pull a domain's strategy + playbook + recent log in one call.
4. Search by keyword with `search_vault`.
5. Keep it tidy — follow **`HOUSEKEEPING.md`** and run its cleanup pass periodically.

## Writing
- Prefer `append` or `replace_section` over `overwrite`.
- Domain logs are append-only — use `append_log`.
- New raw captures go to `raw/` untouched; promote them into a domain later.
- Keep `index.md` current when you add or move notes.
- Never put secrets (tokens, passwords, keys) in notes.

## Structure
- One folder per domain — the folder IS the domain (no server config). Each holds
  `strategy.md`, `playbook.md`, `log.md`, and optionally `contacts.md`.
- `raw/` — the capture inbox.
