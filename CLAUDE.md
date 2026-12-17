# CLAUDE.md

This is a **learning repo**. The owner is preparing for a React Native job and wants to *master* the stack, not just
get working code. The roadmap is in `README.md`; each project folder's README holds its modules.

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
