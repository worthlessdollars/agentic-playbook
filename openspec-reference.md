# OpenSpec Reference

Spec-driven development for agentic teams. Separates **thinking** from **implementing** so agents (and humans) don't build the wrong thing fast.

---

## The Core Idea

Specs are the source of truth. Code implements specs. Changes propose deltas to specs before touching code.

```
Think → Specify → Propose → Build → Test → Archive
```

Without this: agents dive into code, build something plausible, and you discover it's wrong 300 tokens later.

---

## File Structure

```
openspec/
├── project.md              # Who, what, why — project context
├── config.yaml             # Tech stack, conventions, constraints
├── specs/                  # Canonical requirements ("the what")
│   ├── 01-data-model.md
│   ├── 02-auth.md
│   ├── 03-feature-x.md
│   └── ...
├── changes/                # Change proposals ("the how")
│   └── <feature-name>/
│       ├── proposal.md     # Scope, acceptance criteria
│       ├── design.md       # Architecture, tradeoffs
│       ├── tasks.md        # Work breakdown (max 2hr chunks)
│       └── specs/          # Deltas to canonical specs
│           └── feature-delta.md
└── archive/                # Completed changes (reference only)
```

---

## Key Files

### `project.md`
Project context that every agent needs. Hardware, stack, users, conventions, key decisions and WHY they were made.

### `config.yaml`
Build rules and guardrails:
```yaml
rules:
  proposal:
    - Include acceptance criteria
    - Don't exceed scope of the current phase
  tasks:
    - Max 2 hours per task
    - Include verification steps
    - Test on all target devices
```

### `specs/` (Canonical Specs)
Each spec file defines a capability area. These are the **source of truth**. Numbered for reading order, not priority.

### `changes/` (Change Proposals)
Each change is a folder with:
- **proposal.md** — What are we doing and why? What are the acceptance criteria?
- **design.md** — How are we doing it? What tradeoffs did we make?
- **tasks.md** — Ordered work breakdown. Each task ≤ 2 hours.
- **specs/** — What changed in the canonical specs as a result?

---

## Claude Code Skills

| Skill | Purpose |
|-------|---------|
| `openspec-explore` | Think without implementing. Investigate, diagram, question. No code allowed. |
| `openspec-propose` | Create a change proposal with scope and acceptance criteria |
| `openspec-apply-change` | Implement a proposed change (code time) |
| `openspec-archive-change` | Move completed change to archive |

---

## Workflow

### Starting a new feature
```
1. /openspec-explore  → Think through the problem
2. /openspec-propose  → Create proposal with acceptance criteria
3. Human reviews/approves the proposal
4. /openspec-apply-change → Build it, following the tasks
5. /openspec-archive-change → Done, move to archive
```

### Modifying an existing feature
```
1. Read the relevant spec in specs/
2. Read any related changes/ for context
3. Create a new change proposal with spec deltas
4. Build and test
5. Archive
```

---

## Why This Matters for Agent Teams

Without specs, agents optimize for "does the code compile?" instead of "does the feature meet the requirement?" Specs give agents a definition of done that isn't just "the tests pass."

With a Paperclip team:
- **PM** owns the specs and proposals
- **CTO** reviews designs for architectural fit
- **Engineers** implement against tasks.md
- **QA** validates against acceptance criteria in proposal.md
