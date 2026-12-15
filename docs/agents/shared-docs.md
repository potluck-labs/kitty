# Shared docs

`kitty` is the source of truth for the glossary, the ADRs, and the contracts. `kitty-backend`, `kitty-telegram-bot`, and `kitty-ops` each keep word-for-word copies of the parts they use, because agents in those repos never read `kitty` (ADR 0002).

The shared docs are:

- `GLOSSARY.md`
- every ADR in `docs/adr/`
- every file in `contracts/`

## What each repo holds

Update this table in the same PR when a repo gains or loses a shared doc.

| Repo | ADRs | Glossary | Contracts |
|---|---|---|---|
| `kitty-backend` | All except 0008 | Whole file | `channel-api.yaml` |
| `kitty-telegram-bot` | 0001, 0002, 0003, 0005, 0006, 0008, 0010, 0014 | Whole file | `channel-api.yaml` |
| `kitty-ops` | 0002, 0006, 0010 | None | None |

## Changing a shared doc

1. Make the change in `kitty`, on a `docs/<slug>` branch. Never change a shared doc first in a service repo.
2. In the PR, fill in the "Shared docs" checklist. Tick each repo that holds a copy of what changed, or that will use a new ADR, term, or contract file. Update the table above if a repo gains or loses a shared doc.
3. The other person reviews, and the PR merges to `main`.
4. Right after the merge, open one ticket in each ticked repo, and link each ticket in the `kitty` PR. The ticket:
   - names the `kitty` merge commit, for tracing only,
   - names the new `info.version` when it copies `contracts/channel-api.yaml`,
   - lists each file to add, replace, or delete,
   - carries the full new text of each file, so the service repo needs nothing from `kitty`,
   - says what code must change too, if any. A contract change follows expand and contract, and the backend deploys first (ADR 0005).
5. In each service repo, a PR on a `docs/<slug>` branch copies the files word for word from the ticket and says `Closes #n`. Copy whole files, not single paragraphs, so the copy can't drift inside a file. The reviewer checks that each copy matches `kitty` at the merge commit.

A service PR never merges before its `kitty` PR. Step 4 makes sure of that, because its ticket only exists after the merge.

## Service-only decisions and terms

A decision or term that matters to only one service stays in that service's repo ([Team workflow and repo layout](https://github.com/potluck-labs/kitty/issues/8)). It goes in files that are not copies, so the copies stay exact:

- **Local ADRs** go in `docs/adr/local/`, numbered from 0001 in each repo, such as `docs/adr/local/0001-<slug>.md`. Cite them as "local ADR 0001", so that "ADR 0001" always means the one from `kitty`.
- **Local terms** go in `GLOSSARY-LOCAL.md` at the repo root, in the same format as `GLOSSARY.md`. A local term never redefines a term in `GLOSSARY.md`.

If a local decision or term turns out to matter to another repo, move it to `kitty` and follow the steps above. The service PR that copies it down also deletes the local version.

## Text for each service repo

After `/setup-matt-pocock-skills` runs in a service repo, add this section to its `CLAUDE.md`:

```markdown
## Shared docs

`GLOSSARY.md`, the ADRs directly in `docs/adr/`, and the files in `contracts/` are word-for-word copies from the `kitty` repo. Never edit them, except in a PR that closes a ticket carrying the new text from `kitty`. If one of them looks wrong or needs a change, stop and tell the human to change it in `kitty` first.

Decisions and terms that matter only to this repo go in `docs/adr/local/` and `GLOSSARY-LOCAL.md`. Cite a local ADR as "local ADR 0001".
```

In the same repo, change `docs/agents/domain.md` so the skills read both glossaries and both ADR folders, and write new ADRs only to `docs/adr/local/` and new terms only to `GLOSSARY-LOCAL.md`.
