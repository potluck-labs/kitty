## Agent skills

### Issue tracker

Issues live in GitHub Issues on `potluck-labs/kitty`, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

### Shared docs

`GLOSSARY.md`, the ADRs in `docs/adr/`, and the files in `contracts/` are copied word for word into `kitty-backend`, `kitty-telegram-bot`, and `kitty-ops`. A PR that changes any of them fills in the "Shared docs" checklist in the PR template. After it merges, each ticked repo gets a ticket that carries the full new text. See `docs/agents/shared-docs.md`.
