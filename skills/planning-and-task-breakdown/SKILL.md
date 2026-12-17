---
name: planning-and-task-breakdown
description: Breaks work into ordered tasks and bootstraps new project backlogs with Tasks.md. Use when you have a spec or clear requirements and need to break work into implementable tasks, initialize a backlog, estimate scope, or identify parallel work.
---

# Planning and Task Breakdown

## Overview

Decompose work into small, verifiable tasks with explicit acceptance criteria. Good task breakdown is the difference between an agent that completes work reliably and one that produces a tangled mess. Every task should be small enough to implement, test, and verify in a single focused session.

## When to Use

- You have a spec and need to break it into implementable units
- A task feels too large or vague to start
- Work needs to be parallelized across multiple agents or sessions
- You need to communicate scope to a human
- The implementation order isn't obvious

**When NOT to use:** Single-file changes with obvious scope, or when the spec already contains well-defined tasks.

## The Planning Process

### Step 1: Enter Plan Mode

Before writing any code, operate in read-only mode:

- Read the spec and relevant codebase sections
- Identify existing patterns and conventions
- Map dependencies between components
- Note risks and unknowns

**Do NOT write application code during planning.** The output is a plan document saved to `tasks/plan.md` and a task list recorded in the task list target (see Output Files; default: a project-local [Tasks.md](https://github.com/BaldissaraMatheus/Tasks.md) board), not implementation.

### Step 2: Identify the Dependency Graph

Map what depends on what:

```
Database schema
    │
    ├── API models/types
    │       │
    │       ├── API endpoints
    │       │       │
    │       │       └── Frontend API client
    │       │               │
    │       │               └── UI components
    │       │
    │       └── Validation logic
    │
    └── Seed data / migrations
```

Implementation order follows the dependency graph bottom-up: build foundations first.

### Step 3: Slice Vertically

Instead of building all the database, then all the API, then all the UI — build one complete feature path at a time:

**Bad (horizontal slicing):**
```
Task 1: Build entire database schema
Task 2: Build all API endpoints
Task 3: Build all UI components
Task 4: Connect everything
```

**Good (vertical slicing):**
```
Task 1: User can create an account (schema + API + UI for registration)
Task 2: User can log in (auth schema + API + UI for login)
Task 3: User can create a task (task schema + API + UI for creation)
Task 4: User can view task list (query + API + UI for list view)
```

Each vertical slice delivers working, testable functionality.

### Step 4: Write Tasks

Each task follows this structure, whether it lands in the markdown task list or as an item in an external tracker (see Output Files). Every newly created task starts in `TODO`:

```markdown
## Task [N]: [Short descriptive title]

**Description:** One paragraph explaining what this task accomplishes.

**Acceptance criteria:**
- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]

**Verification:**
- [ ] Tests pass: [the repository's focused-test command]
- [ ] Build succeeds: [the repository's build command]
- [ ] Manual check: [description of what to verify]

**Dependencies:** [Task numbers this depends on, or "None"]

**Parent:** [Parent task number, or "None"]

**Children:** [Child task numbers, or "None"]

**Files likely touched:**
- `src/path/to/file.ts`
- `tests/path/to/test.ts`

**Estimated scope:** [Small: 1-2 files | Medium: 3-5 files | Large: 5+ files]
```

### Step 5: Order and Checkpoint

Arrange tasks so that:

1. Dependencies are satisfied (build foundation first)
2. Each task leaves the system in a working state
3. Verification checkpoints occur after every 2-3 tasks
4. High-risk tasks are early (fail fast)

Add explicit checkpoints to the task list target:

```markdown
## Checkpoint: After Tasks 1-3
- [ ] All tests pass
- [ ] Application builds without errors
- [ ] Core user flow works end-to-end
- [ ] Review with human before proceeding
```

## Task Sizing Guidelines

| Size | Files | Scope | Example |
|------|-------|-------|---------|
| **XS** | 1 | Single function or config change | Add a validation rule |
| **S** | 1-2 | One component or endpoint | Add a new API endpoint |
| **M** | 3-5 | One feature slice | User registration flow |
| **L** | 5-8 | Multi-component feature | Search with filtering and pagination |
| **XL** | 8+ | **Too large — break it down further** | — |

If a task is L or larger, it should be broken into smaller tasks. An agent performs best on S and M tasks.

### Converting an Existing Task into a Parent

When an existing large task is split, do not delete it or pretend that the new tickets are unrelated:

1. Keep the original task ID and convert the ticket into an aggregation-only parent.
2. If it is already active or under review, stop new work on the original, preserve completed work and review evidence in the appropriate children, and return the new parent to `TODO` as part of the same conversion. This is a hierarchy-maintenance exception, not a review verdict.
3. Create the smaller leaf tickets in `TODO`, give each one a `Parent` reference, and list every direct child on the parent. Record actual execution ordering separately under `Dependencies`.
4. For a Markdown card, immediately insert the literal word `PARENT` directly after the numeric identifier in its filename, preserving the rest of the filename (for example, `12 PARENT Add reporting.md`). Do not remove the marker when the card changes lanes.
5. Move any residual acceptance criterion or implementation work into a child. The parent may summarize the aggregate outcome, but must not retain work that an agent would implement or review directly.
6. Keep the parent in `TODO` until all direct children are `Done`. Then require a `reviewer` to perform and record an aggregate parent review while the parent remains in `TODO`. Only an `APPROVED` verdict permits the orchestrator to roll the parent directly to `Done`. Nested parent tickets obey the same rule, so descendants are reviewed and roll up from the leaves.

Do not treat a parent as a normal executable task. Parentage expresses containment; `Dependencies` expresses scheduling. Avoid duplicate implementation by ensuring every unit of work belongs to one leaf ticket.

**When to break a task down further:**
- It would take more than one focused session (roughly 2+ hours of agent work)
- You cannot describe the acceptance criteria in 3 or fewer bullet points
- It touches two or more independent subsystems (e.g., auth and billing)
- You find yourself writing "and" in the task title (a sign it is two tasks)

## Output Files

- **Plan document:** Save the implementation plan to `tasks/plan.md`. This is always a markdown file — design decisions, risks, and open questions don't map cleanly onto individual tracker issues.
- **Task list:** Record each task in the **task list target** (defined below).

Create the `tasks/` directory if it does not exist.

**Never overwrite an incomplete plan.** Before writing `tasks/plan.md` or initializing or changing the Tasks.md board, check whether they already exist and still contain open tasks:

- Same work being replanned (the user asked to revise or extend this plan) → update the existing files in place.
- Different work → **stop and ask.** The unchecked tasks may be mid-build in another session. Do not delete, overwrite, or rename the existing files on your own; present the conflict and let the user decide (finish the old plan first, explicitly discard it, or tell you where the new plan should go).

The same rule applies to an external task list target: never bulk-close or delete another plan's open tracker items to make room for new ones.

### Task List Target

The task list target is where tasks and checkpoints are recorded. It is defined once, here; every other reference in this skill defers to it.

- **Default for a new or bootstrapped backlog: Tasks.md.** Configure [Tasks.md](https://github.com/BaldissaraMatheus/Tasks.md) as the project's backlog/Kanban manager. Use a project-local task root suitable for mounting as Tasks.md's `/tasks` volume. Represent workflow lanes as directories and create one Markdown card per task or checkpoint; preserve the Step 4 fields in each card. Every bootstrapped board must contain these five lanes, even when one or more are empty: `TODO`, `In Progress`, `To Review`, `In Review`, and `Done`. Create every new task in `TODO`. During project bootstrap, after creating the task root and initial cards, install and start Tasks.md by executing a `docker run` command based on the upstream Docker installation command, with the resolved absolute local task root mounted at `/tasks/` and a persistent project-local config directory mounted at `/config/`. Choose a non-conflicting container name and host port; do not replace, remove, or overwrite an existing container to make room. Record the exact command that was executed, without placeholders, in project documentation or agent rules so the user can run the same command manually afterward. If Docker is unavailable, the daemon is stopped, or the chosen name or port is occupied, do not claim installation succeeded: preserve the initialized backlog, document the exact command that should be run, and report the blocker.
- **Existing or explicitly designated tracker:** preserve an existing project backlog. If the project's agent rules (`CLAUDE.md`, `AGENTS.md`, etc.) or the user explicitly designate another tracker (for example GitHub Issues, Jira, Linear, or `bd`/beads), use it instead of creating a parallel Tasks.md board. Map the Step 4 structure onto the tracker's fields: acceptance criteria and verification steps in the item body, dependencies via the tracker's linking mechanism (`bd dep add`, "blocked by", etc.). Record Step 5 checkpoints as tracker items too, or as a checklist in the plan document if the tracker has no natural equivalent.

When using an external tracker, note it in `tasks/plan.md` (e.g. "Tasks tracked in Linear project FOO") so downstream steps and future sessions know where to look, and keep the plan document's Task List section as an ordered index of tracker item IDs or links rather than a duplicate checklist.

### Required Workflow

The five statuses `TODO`, `In Progress`, `To Review`, `In Review`, and `Done` must always exist in every bootstrapped backlog. Tasks move forward exactly one status at a time:

`TODO` -> `In Progress` -> `To Review` -> `In Review` -> `Done`

- All tasks start in `TODO`.
- A backlog worker moves a task to `In Progress` when implementation begins and to `To Review` only after implementation and validation finish.
- A reviewer moves a `To Review` task to `In Review` before inspecting its implementation.
- An `APPROVED` review moves the task from `In Review` to `Done`.
- For executable leaf tickets, a `CHANGES_REQUESTED` review is the only backward transition: prepend the complete review report to the top of the task description, then move the task from `In Review` to `TODO`.
- Do not skip statuses, combine transitions, or use `Done` before independent approval.
- Parent aggregation cards are lifecycle exceptions: they remain in `TODO` and are never claimed by a worker. Once all direct children are `Done` and the parent has no residual implementation work, a `reviewer` reviews the aggregate parent without moving it to `In Review`. The reviewer verifies child approvals and evidence, parent acceptance coverage, hierarchy integrity, and absence of residual work, then records `APPROVED`, `CHANGES_REQUESTED`, or `BLOCKED` on the parent. Only `APPROVED` permits the orchestrator's roll-up transition `TODO` -> `Done`; other verdicts leave it in `TODO` and required work must be represented by new or reopened children. Converting an active ticket into a parent returns it to `TODO`; if a child is later reopened, return every affected ancestor from `Done` to `TODO` first. These hierarchy-maintenance transitions do not permit ordinary tasks to skip lanes or review.
- For an existing or external tracker, preserve its storage mechanism but ensure these statuses exist and map them exactly unless the user explicitly directs otherwise.

## Plan Document Template

```markdown
# Implementation Plan: [Feature/Project Name]

Source spec: [path to the spec this plan was generated from, e.g. SPEC.md or SPEC-<change>.md; omit if no spec]

## Overview
[One paragraph summary of what we're building]

## Architecture Decisions
- [Key decision 1 and rationale]
- [Key decision 2 and rationale]

## Task List

### Phase 1: Foundation
- [ ] Task 1: ...
- [ ] Task 2: ...

### Checkpoint: Foundation
- [ ] Tests pass, builds clean

### Phase 2: Core Features
- [ ] Task 3: ...
- [ ] Task 4: ...

### Checkpoint: Core Features
- [ ] End-to-end flow works

### Phase 3: Polish
- [ ] Task 5: ...
- [ ] Task 6: ...

### Checkpoint: Complete
- [ ] All acceptance criteria met
- [ ] Ready for review

## Risks and Mitigations
| Risk | Impact | Mitigation |
|------|--------|------------|
| [Risk] | [High/Med/Low] | [Strategy] |

## Open Questions
- [Question needing human input]
```

When tasks live in an external tracker, keep the Task List section above as an ordered index of tracker item IDs or links instead of a duplicate checklist.

## Parallelization Opportunities

When multiple agents or sessions are available:

- **Safe to parallelize:** Independent feature slices, tests for already-implemented features, documentation
- **Must be sequential:** Database migrations, shared state changes, dependency chains
- **Needs coordination:** Features that share an API contract (define the contract first, then parallelize)

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "I'll figure it out as I go" | That's how you end up with a tangled mess and rework. 10 minutes of planning saves hours. |
| "The tasks are obvious" | Write them down anyway. Explicit tasks surface hidden dependencies and forgotten edge cases. |
| "Planning is overhead" | Planning is the task. Implementation without a plan is just typing. |
| "I can hold it all in my head" | Context windows are finite. Written plans survive session boundaries and compaction. |
| "The old `tasks/plan.md` is stale, I'll just replace it" | Unchecked tasks may be mid-build in another session. Overwriting them destroys work state that exists nowhere else. Stop and ask. |

## Red Flags

- Starting implementation without a written task list
- Overwriting a `tasks/plan.md` or an existing Tasks.md board that still has open tasks for different work, without asking
- Creating a parallel backlog when the project already has a designated tracker
- Bootstrapping a new backlog without configuring Tasks.md as its Kanban manager
- Bootstrapping a new Tasks.md backlog without running its project-specific `docker run` command or documenting the exact command for manual reuse
- Tasks that say "implement the feature" without acceptance criteria
- No verification steps in the plan
- All tasks are XL-sized
- No checkpoints between tasks
- Dependency order isn't considered

## Verification

Before starting implementation, confirm:

- [ ] Every task has acceptance criteria
- [ ] Every task has a verification step
- [ ] Task dependencies are identified and ordered correctly
- [ ] Tasks are recorded in the task list target (Tasks.md for a new or bootstrapped backlog)
- [ ] The five required workflow statuses exist, every new task is in `TODO`, and the permitted transitions are documented
- [ ] Split tasks have reciprocal parent/child links; Markdown parent filenames contain `PARENT` after the number; parents remain in `TODO` until all children are `Done` and an aggregate parent review is `APPROVED`
- [ ] The Tasks.md task root and configuration are discoverable to future sessions
- [ ] For a new Tasks.md backlog, the project-specific `docker run` command was executed successfully, and that exact command was documented; otherwise the command and blocker were documented explicitly
- [ ] No pre-existing incomplete plan was overwritten without explicit user confirmation
- [ ] No task touches more than ~5 files
- [ ] Checkpoints exist between major phases
- [ ] The human has reviewed and approved the plan

## See Also

Acceptance criteria are per-task and answer "did we build the right thing?". They sit on top of the project-wide Definition of Done, the standing bar every task clears before it counts as done. See `references/shared/definition-of-done.md`.
