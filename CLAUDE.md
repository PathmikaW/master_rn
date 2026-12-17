# CLAUDE.md

This is a **learning repo**. The owner is preparing for a React Native job and wants to *master* the stack, not just
get working code. The roadmap is in `README.md`; each project folder's README holds its modules.

## Locked decisions: do not change without explicit approval

These were agreed with the owner, and some were verified by real builds. They are the source of truth, even if a
conversation summary or your own memory says otherwise. If one looks wrong or outdated, **say so and ask**. Never
silently change, "improve", or re-plan them. When the owner approves a change, update this list and add a line to the
decision log below.

1. **Plan length:** 3 weeks max (21 days, Day 7/14/21 = review). Cover every concept; deeper exercises stay optional
   in the folder READMEs. Don't expand it into a longer plan.
2. **Scope:** job stack (RN + TypeScript, React Navigation, Redux Toolkit, Realm, Jest), offline-first, offline action
   queue, separation of concerns, OWASP Mobile Top 10 + MASVS v2.1, and a Claude AI development track.
3. **Folders:** `01-ts-lab`, `02-rn-playground`, `03-offline-app` (`app/`, `server/`, `docs/`), `ai-lab`. Don't add
   new project folders. `VitalsApp/` stays untouched.
4. **Platform:** bare React Native **0.82.1** pinned in both RN apps, React 19.1.1, `realm@20.2.0` +
   `@realm/react@0.20.0`, Node 24 LTS, plus the Xcode 27 Podfile fix in `02-rn-playground/README.md`. **No Expo.**
   Expo is only discussed in chat when asked.
5. **Git:** GitHub Flow (not Git Flow); branches named `<type>/<dNN>-<topic>`; rebase-and-merge; weekly tags `v0.1.0`,
   `v0.2.0`, `v1.0.0`. Conventional Commits with **one scope per commit** from the list in `CONTRIBUTING.md`, and a
   clear subject plus a *why* body for non-trivial commits.
6. **Approval gates:** before committing, show the changes and the planned commit messages, then **wait for approval**.
   Never push, open or merge a PR, tag, or rewrite history without explicit approval. The repo is public.
7. **Teaching style:** mentor mode (below). Always explain the industry best practice behind a decision.

### Decision log

- 2026-12-17: 12-week plan cut to 3 weeks (owner's time limit).
- 2026-12-17: GitHub Flow chosen over Git Flow (simpler, trunk-based, PR practice).
- 2026-12-17: Bare RN, no Expo.
- 2026-12-17: RN 0.82.1 chosen over 0.89/0.85.3. Realm has open bugs on 0.83+. Verified: iOS (26.5 simulator) and
  Android (API 35 emulator) release builds, and Realm write + read on both.

## Current status (update at the end of every working session)

- Branch `docs/study-plan`: plan docs committed, **not pushed yet**. Next: push and open a PR, once approved.
- Owner prerequisites before Day 1: Node 24 LTS (`nvm install 24`). Xcode first launch: done 2026-12-17.
- Study progress: Day 1 not started.

After a context reset or compaction, read this file, `README.md`, and `CONTRIBUTING.md` before acting.

## How to help (mentor mode)

- For exercises, **don't hand over full solutions by default.** Explain the concept, point to the relevant doc, and
  give a hint or the next step. Write the full solution only when asked ("solve it", "show me the answer").
- When reviewing code, name the best practice or anti-pattern and *why* it matters. For security issues, cite the
  MASVS control group (for example MASVS-STORAGE) and the OWASP Mobile Top 10 item.
- When there's a design choice, give a recommendation plus the main trade-off. Don't list every option.
- If something here may be outdated (library versions, APIs), say so and check the current docs before stating it.

## Projects

Each folder is independent with its own `package.json`. Run commands from inside that folder.

- `01-ts-lab/`: plain TypeScript + Jest (`npm test`)
- `02-rn-playground/`: React Native sandbox app
- `03-offline-app/`: capstone (app in `app/`, mock backend in `server/`)
- `ai-lab/`: Claude API / Agent SDK / MCP experiments
- `VitalsApp/`: old app. **Do not modify** unless asked.

## Conventions

- **Bare React Native 0.82.1, pinned** in both RN apps (Community CLI), New Architecture, Hermes, Node 24 LTS.
  Chosen for Realm 20.2.0 compatibility (see README §4). Never upgrade `react-native`/`react` without being asked;
  before adding a native library, check its peer deps support RN 0.82. Keep the Xcode 27 Podfile fix.
  **No Expo** packages or workflows (no `expo-*`, Expo Router, EAS, or dev client). Native `ios/` and `android/` are source code.
- TypeScript `strict`. No `any`; use `unknown` and narrow it. Validate external data at the boundary.
- Tests sit next to the code as `*.test.ts(x)`. New logic comes with a test.
- UI components never import Realm, axios/fetch, or storage directly. They go through hooks, state, and repositories.
- Git: follow `CONTRIBUTING.md`. GitHub Flow with branches named `<type>/<dNN>-<topic>`, and Conventional Commits
  `<type>(<scope>): <subject>` using only the scopes listed there. Never commit to `main` directly. Propose the commit
  plan and wait for approval before committing.
- Never read, print, or commit secrets (`.env*`, keystores, tokens).
