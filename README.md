# system2specs v2

A spec system that lets one or several AI coding agents **plan** a software project from a one-line goal and then **build** it, in parallel, using nothing but a git repository and markdown files. Works with Claude Code, Codex, Cursor, Windsurf, Gemini CLI, Copilot and any agent that reads `AGENTS.md`.

## How it works

```
Goal ─► Plan mode (P0–P7) ─► approved baseline ─► Build mode (task by task) ─► Release mode
          │ gates G1 scope · G2 architecture · G3 baseline         │                 │ gate G4 release
          └ specs in .specs/ (tiers 0–5)                           └ claim branches, worktrees, evidence
```

- **Plan mode** (`.specs/agents/planning_pipeline.md`) turns a goal into scope, architecture, contracts, milestones, vertical slices and task contracts. Four human gates; everything else is automatic.
- **Build mode** (`.specs/agents/lifecycle.md`) implements one task at a time, tests first, inside a declared file scope.
- **Release mode** (`.specs/operations/`) verifies the whole goal, then produces the handoff pack.

## Quick start

1. Copy `AGENTS.md`, `CLAUDE.md` and `.specs/` into the root of your project repository and commit.
2. Open your agent in the repo and give it the kickoff prompt below.
3. Answer the gate questions (batched; the agent states what it assumed).
4. After Gate G3 approval, start one or more Build sessions (each in its own terminal or tool).

### Kickoff prompt (Plan mode)

```
Read AGENTS.md and .specs/_index.md. You are the orchestrator in Plan mode.
Goal: <one paragraph describing what to build>
Profile: <Light | Standard | Deep | decide for me>
Autonomy: A2
Follow .specs/agents/planning_pipeline.md. Ask me only at gates G1–G3 and for items
listed in .specs/agents/human_gates.md. Record assumptions in foundation/assumptions.md.
Stop after Gate G3 with the decision summary.
```

### Build session prompt

```
Read AGENTS.md and .specs/_index.md. You are a builder in Build mode, session prefix <cc|cx|cr|ws|gm>.
Follow .specs/agents/onboarding.md, then the loop in .specs/agents/lifecycle.md.
Pick work with `bash .specs/tools/specs.sh next` and claim it with `specs.sh claim`.
```

### Release prompt

```
Read AGENTS.md. You are the verifier in Release mode. Follow .specs/operations/release_plan.md
and .specs/agents/verification.md, then prepare the Gate G4 summary and handoff pack.
```

## Profiles

| Profile | Use for | Gates | Files |
|---|---|---|---|
| Light | Small, single-purpose, days | G1, G3, G4 | Core files only (● in `_index.md`) |
| Standard | Typical product, weeks | G1–G4 | Core + most optional files |
| Deep | Complex, regulated, months | G1–G4 + extra reviews | Everything |

`foundation/component_catalog.md` lists about 120 planning components and where each lives.

## Running several agents without a server

- Every session works in its own git worktree (`agent/{session_id}`).
- A task is claimed by pushing `claim/TASK-NNN`; git rejects the second pusher, so claims are atomic.
- A task is done when `.specs/state/completed/TASK-NNN.md` is on `main`.
- Each session writes only its own files (session file, message stream); the board is derived.
- An integrator (the human by default) is the only one who merges to `main`.

`bash .specs/tools/specs.sh` is an optional helper (`check`, `status`, `next`, `claim`, `renew`, `release`, `scope`, `messages`). Every command is also described as manual git steps in `.specs/coordination/protocol.md`.

## Limits

- Nothing enforces the rules except the agents' compliance, the helper script, and CI if you add `specs.sh check` and `specs.sh scope` to it.
- Claims are atomic only against a shared remote; with no remote there is no cross-machine protection.
- The helper script has been tested on a small sample, not on large task sets.
- Estimates and budgets are only as good as the calibration data in `state/learning_log.md`.
- Planning quality still depends on a clear goal and on the human reading the gate summaries.

## Layout

```
AGENTS.md  CLAUDE.md
.specs/
  _index.md                 map, vocabulary, regeneration rules
  foundation/ domain/ architecture/ contracts/ implementation/ execution/   (tiers 0–5)
  coordination/ agents/ state/ operations/ tools/
  CHANGELOG.md
```
