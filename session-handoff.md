# Session Handoff Protocol

How to end an agentic session so the next one can start clean.

---

## The Handoff File

Every session should produce a snapshot that answers five questions:

### 1. What was done?
- List committed changes (with commit hashes)
- List uncommitted changes (with file paths)
- What features/fixes were implemented?

### 2. What's broken?
- Known bugs, unverified features
- Things that "work in tests" but haven't been verified on real devices
- Error messages or stack traces observed

### 3. What's next?
- Prioritized list of remaining work
- What the user asked for that didn't get done
- Dependencies between tasks

### 4. What did we learn?
- Mistakes made (and how to avoid them)
- Surprising discoveries about the codebase
- System state gotchas (paths, ports, installed apps)

### 5. What does the user care about?
- Their actual goal (not what we inferred)
- Feedback they gave about our approach
- Preferences for how to work

---

## Where to Save

```
~/.claude/projects/<project-path>/memory/
├── MEMORY.md                              # Index (always loaded)
├── session_YYYY-MM-DD_<topic>.md          # Session snapshots
├── best_practices.md                      # Accumulated learnings
├── feedback_<topic>.md                    # User corrections
└── user_profile.md                        # Who the user is
```

**MEMORY.md** is the index — keep it under 200 lines. It should contain only links to memory files with brief descriptions. Never put memory content directly in MEMORY.md.

---

## Template

```markdown
---
name: Session snapshot (YYYY-MM-DD)
description: One-line summary of what happened
type: project
---

## What was done
- [commit hash] Description of changes
- Uncommitted: list of files

## What's broken
- Bug description (priority)

## What's next
1. Highest priority task
2. Next task
3. ...

## Lessons learned
- Mistake → what to do instead
- Discovery → how to use it

## User feedback
- Direct quotes or paraphrased corrections
```

---

## For Multi-Agent Teams (Paperclip)

When handing off to a Paperclip team, also create:
- A **Desktop handoff file** with full context (specs, architecture, team roles)
- **Issue backlog** in Paperclip with tasks derived from "what's next"
- **Project workspace** pointing to the repo and local directory

The handoff file should be self-contained — assume the next agent has never seen this codebase.
