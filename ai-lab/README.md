# ai-lab: Claude-based AI development

**Goal:** use Claude to work *faster without getting worse*. That means you still understand, test, and own every line.
The AI modules run **in parallel** with the RN modules (see root README). Practise each one on your real RN work that same day (see the day plan in the root README).

```
ai-lab/
  prompts/        your reusable prompt library (what worked, what didn't)
  api/            Claude API scripts (TypeScript, @anthropic-ai/sdk)
  mcp-server/     your own MCP server for the capstone's mock backend
  agent/          a small Claude Agent SDK agent
  NOTES.md        daily log: task, time with vs without AI, what went wrong
```
Claude Code's own config lives at the repo root, where Claude Code reads it: `CLAUDE.md`, `.claude/settings.json`,
`.claude/skills/`, `.claude/agents/`, and `.mcp.json`.

> Claude Code changes fast. Before each module, skim the changelog and docs at **code.claude.com/docs**. If a
> command below has moved, the docs win.

---

## A1: Claude Code foundations 🟢 (Week 1, Day 1)

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Read this repo's `CLAUDE.md`. Then improve it yourself: add the commands that actually work in `01-ts-lab`. Learn the memory hierarchy: user (`~/.claude/CLAUDE.md`) → project → nested folder files. | Claude runs the right test command without being told. |
| 2 | Permissions: create `.claude/settings.json`. Allow `npm test` / `npx tsc`, and **deny reading `.env*`**. Learn the permission modes and when *not* to auto-approve. | Claude can't read a dummy `.env`. |
| 3 | **Plan mode** for M01 exercise 4: have Claude plan, critique the plan, *then* implement. | You rejected or changed at least one plan step. |
| 4 | Context hygiene: `/context`, `/clear` between unrelated tasks, `/compact`, and rewinding to a checkpoint. | You know when a long session is making answers worse. |
| 5 | Prompting: give context + constraints + **a way to verify** ("make the tests in X pass; don't change the tests"). Save 5 good prompts in `prompts/`. | Prompt library started. |

**Best practice:** the biggest quality lever is giving Claude a way to check its own work (tests, type checks, lint).

## A2: The AI dev loop 🔵 (Week 1, Day 6)

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Explore → Plan → Code → Verify on M05 exercise 5 (optimistic like). | Each step done separately, not in one giant prompt. |
| 2 | **TDD with Claude:** *you* write failing tests, Claude implements, you review. Then try the reverse. Note which works better. | Comparison in NOTES.md. |
| 3 | Review AI code like a senior: run `/code-review` and `/security-review` on your branch, check every claim against the code, and reject at least one false positive with a reason. | Review notes committed. |
| 4 | Debugging: paste a real red-screen stack trace, then ask for *hypotheses*, not fixes. | Root cause found, not symptom patched. |
| 5 | Git: small commits, Claude writes commit messages, *you* read every diff before committing. | Clean history on the branch. |

## A3: Customising Claude for this repo 🟣 (Week 2, Day 12)

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | **Skill:** `.claude/skills/rn-feature/SKILL.md` scaffolds a feature folder in *your* architecture (ui/state/data/domain + tests). | One prompt → correct structure. |
| 2 | **Skill:** `masvs-check` reviews a diff against your MASVS table in `03-offline-app/README.md`. | Catches a planted AsyncStorage token. |
| 3 | **Subagent:** `.claude/agents/test-writer.md`, which only writes RNTL tests and follows M06 rules. | Delegated tests pass and follow the rules. |
| 4 | **Hooks:** a PostToolUse hook runs prettier + `tsc --noEmit` after edits. A PreToolUse hook blocks edits to `VitalsApp/`. | Both trigger correctly. |
| 5 | Parallel work: two sessions in separate git worktrees (e.g. queue logic vs UI). | Merged without conflicts. |

## A4: MCP (Model Context Protocol) 🟣 (Week 3, Day 16)

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Connect an existing MCP server (e.g. GitHub) and use it from Claude Code. Learn project-scoped `.mcp.json` vs user scope. | Claude reads your repo's issues. |
| 2 | Build `mcp-server/` with the TypeScript MCP SDK: tools `get_queue_state`, `set_chaos`, `list_conflicts` that talk to the capstone's mock server. | Claude can make the backend flaky and then inspect the result while you debug M10. |
| 3 | Security: treat tool outputs as untrusted (prompt injection), use least-privilege tools, and never put secrets in tool results. | Threat notes in NOTES.md. |

## A5: Claude API + Agent SDK 🔴 (Week 3, Day 18)

**Setup:** `npm i @anthropic-ai/sdk` in `ai-lab/api/`. Authenticate with **`ant auth login`** (browser sign-in to a
Claude Console account; no key to manage), or set `ANTHROPIC_API_KEY`. If Claude Code warns that its own `/login`
is expiring, run `/login` first, or Claude Code may switch to the Console sign-in and bill that organization.
Default model: `claude-opus-5-5`. Check platform.claude.com/docs for current models.

**Choose the simplest tier that works:** single call → code-driven workflow → tool use → agent.

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Single call: summarise an inspection's notes. Read `usage` tokens and cost. | You know what a call costs. |
| 2 | **Structured outputs:** extract `{title, issues[], severity}` from free-text notes, validated against a schema. | No string parsing. |
| 3 | Streaming plus typed error handling (rate limit vs connection vs 4xx). | Handles a 429 gracefully. |
| 4 | Tool use: give Claude a `search_inspections` tool backed by your mock API. | Multi-step answer with tool calls. |
| 5 | Prompt caching: cache a long system prompt and verify `cache_read_input_tokens > 0`. | Measured saving. |
| 6 | **Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk`, docs: code.claude.com/docs/en/agent-sdk): build a "test-gap finder" agent that reads `03-offline-app` and proposes missing tests. | Useful output on your own code. |
| 7 | **Evals:** 10 sample notes with expected extractions, plus a script that scores #2. Change the prompt and re-score. | You improve a prompt with numbers, not vibes. |

**Mobile note:** never ship an API key inside a mobile app (MASVS-STORAGE/CODE). Mobile clients call *your* backend, which calls Claude.

## A6: AI at team scale + AI security ⭐ (Week 3, Day 19)

| # | Exercise | Done when |
| --- | --- | --- |
| 1 | Install the Claude Code CLI. Run headless `claude -p` in a script (e.g. generate release notes from `git log`). | Script in `ai-lab/`. |
| 2 | GitHub Actions: Claude reviews PRs on this repo. | A PR gets an AI review comment. |
| 3 | Package your skills, agents, and hooks as a **plugin** you could share with your new team. | Installs cleanly in a fresh clone. |
| 4 | **OWASP Top 10 for LLM Applications:** prompt injection, sensitive info disclosure, supply chain (AI-suggested packages that don't exist or are malicious), excessive agency. Map each risk to a rule in your setup. | Checklist in NOTES.md. |
| 5 | Measure: compare your NOTES.md entries, with vs without AI, on time, defects, and understanding. Decide where AI helps you most. | Your own written AI working agreement. |

**Teach-back:** Explain to a teammate how you use Claude safely on a production codebase: context, verification,
permissions, review, secrets, and when you *don't* use it.
