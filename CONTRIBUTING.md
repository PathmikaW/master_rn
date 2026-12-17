# Git workflow

## Branching strategy: GitHub Flow (not Git Flow)

**Decision:** use **GitHub Flow**: one long-lived branch (`main`), short-lived topic branches, merged through a pull request.

**Why not Git Flow:** Git Flow (`develop`, `release/*`, `hotfix/*`) was designed for software shipped as versioned
releases with several versions supported at once. Most teams now prefer trunk-based styles like GitHub Flow, because
long-lived branches cause merge pain and slow feedback. GitHub Flow is simpler and keeps `main` always working. It
also gives you PR practice, which is what you'll do daily at work.

**Know Git Flow anyway**, in case your team uses it: `main` holds released code; `develop` is the integration branch;
`feature/*` branches off `develop`; `release/x.y` branches off `develop` to stabilise and merges into both `main` and
`develop`; `hotfix/*` branches off `main` and merges into both. Mobile teams sometimes keep `release/*` branches
because app-store review delays releases. Ask your team which model they use.

## The flow

```
main ──●───────────●───────────●──── (always working; tagged at the end of each week)
        \         / \         /
         feat/d04-navigation  feat/d05-redux-toolkit
```

1. Update: `git switch main && git pull`
2. Branch: `git switch -c <type>/<dNN>-<topic>`
3. Commit small, focused Conventional Commits (below).
4. Push and open a PR: `git push -u origin HEAD && gh pr create --fill`
5. Review: CI (once it exists, Day 17), `/code-review`, and read the diff yourself.
6. Merge with **rebase and merge** (keeps every commit on a straight `main`), then delete the branch.
7. At the end of each week, tag a release: `v0.1.0` (week 1), `v0.2.0` (week 2), `v1.0.0` (week 3).

### Branch names

`<type>/<dNN>-<short-topic>`, lower-case with hyphens. The `dNN` is the plan day, which keeps the history easy to scan.

| Example | When |
| --- | --- |
| `feat/d01-typescript-basics` | daily exercise work |
| `fix/d13-queue-restart-recovery` | fixing a bug found later |
| `docs/study-plan` | plan or README changes, no day |
| `chore/commitlint-setup` | tooling |

## Commit messages: Conventional Commits 1.0

```
<type>(<scope>): <subject>

[optional body: WHY the change was made, not what]

[optional footer: BREAKING CHANGE: ..., Refs: #12]
```

**Subject rules:** imperative mood ("add", not "added"); lower-case start; no full stop; 72 characters or fewer;
specific ("add exponential backoff with jitter", not "update code").

### Types

| Type | Use for |
| --- | --- |
| `feat` | new feature or exercise implementation |
| `fix` | bug fix |
| `test` | adding or fixing tests only |
| `refactor` | code change with no behaviour change |
| `perf` | performance improvement |
| `docs` | documentation, notes, ADRs |
| `style` | formatting only |
| `build` | dependencies, package.json, native build config |
| `ci` | GitHub Actions |
| `chore` | anything else (tooling, gitignore) |

### Scopes: always one, from this list

| Scope | Covers |
| --- | --- |
| `repo` | root files: `.gitignore`, `CONTRIBUTING.md`, repo tooling |
| `plan` | the roadmap in root `README.md` |
| `claude` | `CLAUDE.md`, `.claude/` (skills, agents, hooks, settings), `.mcp.json` |
| `ts-lab` | `01-ts-lab/` |
| `playground` | `02-rn-playground/` |
| `offline-app` | `03-offline-app/app/` |
| `server` | `03-offline-app/server/` (mock backend) |
| `ai-lab` | `ai-lab/` |
| `ci` | `.github/workflows/` |

One commit = one scope. If a change touches two scopes, it's usually two commits.

### Good vs bad

| ✅ Good | ❌ Bad |
| --- | --- |
| `feat(ts-lab): add Zod parser for inspection API payloads` | `added stuff` |
| `test(playground): cover disabled state of Button` | `feat: tests` (no scope, wrong type) |
| `feat(offline-app): persist outbox actions in the same Realm write` | `feat(offline-app): queue, sync, ui, fixes` (too much in one) |
| `fix(server): return 409 when version is stale` | `Fix(Server): Fixed bug.` |
| `docs(offline-app): add ADR-002 on conflict resolution` | `docs: update` |

## Enforcing it (optional, Day 7 catch-up exercise)

Add **commitlint** (`@commitlint/config-conventional` with a `scope-enum` matching the table above) plus a
**husky** `commit-msg` hook at the repo root, so a bad message is rejected before it's committed.
