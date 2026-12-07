# doop: agent notes

Read `~/.config/agents/ETIQUETTE.md` first. This file adds only doop facts. `CLAUDE.md` is upstream's and stays
upstream's (we add only its last line, the import of this file); our notes live here.

AJ's fork of `doop-design/doop` (design canvas + MCP server), used as the design surface for AlterEgo UI
(Track A, M23; see AlterEgo `.agents/skills/alterego-ui-design/SKILL.md`).

## Remotes and branches
These replace the etiquette's `beta` flow.
- `origin` is our fork `ajdroid270/doop`. `upstream` is `doop-design/doop`: push is disabled, never push there and
  never open a PR there.
- `main` mirrors upstream only. Never commit to it. Update it with
  `git fetch upstream && git merge --ff-only upstream/main`.
- Our changes live on the long-lived branch `aj`. Task worktrees branch from it and merge back into it:
  ```
  git -C ~/Desktop/MyProjects/Repos/doop fetch origin aj:aj   # creates or fast-forwards local aj
  wt new ~/Desktop/MyProjects/Repos/doop <name> aj
  ```
- Pushing `aj` to `origin` is pre-approved. Any other push needs AJ's go.
- To take upstream changes, fast-forward `main`, then merge `main` into `aj`. Never rebase `aj`: it is published.

## Rules
- Commit subjects are Conventional Commits (`CONTRIBUTING.md`, `commitlint.config.js`), e.g. `docs: …`.
- Code style, TypeScript rules and project layout: follow `CLAUDE.md`, `.context/CODESTYLE.md` and `CONTRIBUTING.md`.
- Keep edits to upstream's files as small as possible, to limit merge conflicts.

## Gate (rule 5 of the etiquette)
Run it in a Rex worker and monitor status only (never run builds or tests inside an agent turn). A fresh worktree
has no `node_modules`, hence the install:
```
GATE="bun install --frozen-lockfile && bun run typecheck && bun run lint && bun run format:check && bun run test && bun run build"
dispatch-worker --role gate --cwd "$PWD" --name gate-<task> --cmd "$GATE"
# or directly in Rex:
rex window new gate-<task> -- sh -c "$GATE"
rex wait gate-<task> && rex capture -b gate-<task> --trim | tail -n 40
```
