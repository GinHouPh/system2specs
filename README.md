# system2specs

**A git-based specification workflow for planning, building, and releasing software with AI coding agents.**

system2specs turns a product goal into an approved, traceable plan, then guides agents through small, scoped implementation tasks. It uses Markdown specifications and Git coordination, so a project can adopt it without introducing a separate planning server.

The workflow is designed for repositories used with Claude Code, Codex, Cursor, Windsurf, Gemini CLI, Copilot, and other agents that can read repository instructions.

## What it provides

- **Structured planning:** A tiered specification set takes a project from its goal through scope, requirements, architecture, contracts, milestones, and task definitions.
- **Human decision gates:** People review scope, costly architecture choices, the approved baseline, and release readiness.
- **Scoped implementation:** Each build task defines its requirements, context, included files, tests, and completion evidence.
- **Git-based coordination:** Agents can work in separate worktrees and claim tasks through Git branches, without a coordination server.
- **Traceability:** Requirements connect to tasks and completion evidence, making progress and gaps easier to review.

## Workflow

```text
Project goal
    ↓
Plan (P0–P7): define scope, requirements, architecture, contracts, and tasks
    ↓
Gates G1–G3: approve scope, key decisions, and the baseline
    ↓
Build: claim and implement scoped tasks with tests and evidence
    ↓
Release: verify the project and prepare its handoff
```

The specifications live in `.specs/`. The [spec index](.specs/_index.md) maps the files and explains which ones apply to each project profile.

### Plan

The planning pipeline converts a goal into a reviewed baseline. It records assumptions, defines measurable acceptance criteria, selects an architecture, freezes contracts, and breaks work into vertical slices and task contracts. Human decisions are grouped at gates G1 (scope), G2 (architecture), and G3 (baseline).

### Build

Build sessions select an unblocked task, claim it, and work within its declared file scope. The workflow calls for tests first, verification against the project’s documented commands, and a completion evidence file for each finished task.

### Release

Release mode follows the verification and release plans, checks the evidence against the requirements, and prepares a handoff. Gate G4 is the human release decision.

## Getting started

Copy `AGENTS.md`, `CLAUDE.md`, and `.specs/` into the root of the software project repository, then commit them. Start a planning session with an agent that reads `AGENTS.md`.

### Planning prompt

```text
Read AGENTS.md and .specs/_index.md. You are the orchestrator in Plan mode.
Goal: <describe what to build>
Profile: <Light | Standard | Deep | decide for me>
Autonomy: A2
Follow .specs/agents/planning_pipeline.md. Ask me only at the gates and for items
listed in .specs/agents/human_gates.md. Record assumptions in
.specs/foundation/assumptions.md. Stop after Gate G3 with the decision summary.
```

### Build prompt

After the baseline is approved, start a build session in its own worktree:

```text
Read AGENTS.md and .specs/_index.md. You are a builder in Build mode.
Follow .specs/agents/onboarding.md, then .specs/agents/lifecycle.md.
Pick an unblocked task and claim it before editing source files.
```

### Release prompt

```text
Read AGENTS.md. You are the verifier in Release mode.
Follow .specs/operations/release_plan.md and .specs/agents/verification.md.
Prepare the Gate G4 summary and handoff pack.
```

## Project profiles

Choose a profile based on project scope and complexity. The profile determines which specification files and reviews are required.

| Profile | Typical use | Specification depth |
|---|---|---|
| **Light** | Small, single-purpose projects | Core specification files |
| **Standard** | Typical product work | Core files and most applicable optional files |
| **Deep** | Complex, regulated, or large projects | Full specification set and additional reviews |

See `.specs/foundation/component_catalog.md` for component coverage and `.specs/_index.md` for the required files by profile.

## Working with multiple agents

Each agent session uses its own Git worktree. A task claim is represented by a `claim/TASK-NNN` branch; with a shared remote, Git makes competing claims atomic. Agents write only to their assigned session files and task scope. The integrator—usually a human—reviews and merges completed work.

The optional helper script provides commands for checking specifications, viewing status, finding and claiming work, releasing claims, checking scope, and reading messages:

```bash
bash .specs/tools/specs.sh check
bash .specs/tools/specs.sh status
bash .specs/tools/specs.sh next
bash .specs/tools/specs.sh claim TASK-001
```

Run `bash .specs/tools/specs.sh --help` for the full command list. The helper is optional; the coordination protocol also documents the manual Git steps.

## Repository structure

```text
AGENTS.md                 Universal agent instructions
CLAUDE.md                 Claude Code entry point
.specs/
  _index.md               Specification map and regeneration rules
  foundation/             Product brief, assumptions, and project context
  domain/                 Capabilities, user stories, and business rules
  architecture/           System, module, data, and security design
  contracts/              API, database, and interface contracts
  implementation/         Coding, infrastructure, and testing guidance
  execution/              Milestones, tasks, and dependency planning
  agents/                 Planning, build, and verification runbooks
  coordination/           Claims, sessions, and agent messages
  state/                  Decisions, change requests, and evidence
  operations/             Release and handoff plans
  tools/                  Optional specification helper
```

## Important limitations

- The workflow depends on agents and contributors following the repository instructions; the Markdown files do not enforce themselves.
- Task claims coordinate across machines only when agents share a remote.
- The helper script has been tested on a small sample, not large task sets.
- Planning estimates and budgets depend on project inputs and calibration data.
- A clear goal and human review at the gates remain important to planning quality.

## Further reading

- [Agent entry point](AGENTS.md)
- [Specification index](.specs/_index.md)
- [Planning pipeline](.specs/agents/planning_pipeline.md)
- [Build lifecycle](.specs/agents/lifecycle.md)
- [Coordination protocol](.specs/coordination/protocol.md)
- [Release plan](.specs/operations/release_plan.md)
