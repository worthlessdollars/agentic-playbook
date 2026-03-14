# Context Management

Your context window is your most expensive resource. Every tool output, every file read, every screenshot consumes it. When it fills up, the system compresses prior messages and you lose nuance. Manage it deliberately.

---

## Install context-mode

The single highest-impact thing you can do for session longevity:

```
/plugin marketplace add mksglu/context-mode
/plugin install context-mode@context-mode
```

Then restart Claude Code.

### What it does
- Intercepts Bash, Read, WebFetch, Grep, and Task tool outputs
- Compresses raw dumps into clean summaries
- **315KB of raw data → 5.4KB of summaries (98% reduction)**
- Tracks file edits, git ops, tasks, and decisions in a SQLite index
- When context compacts, retrieves only what's relevant via FTS5/BM25 search

### When to install
At the start of every project. The savings compound — a session that would hit context limits in 30 minutes can run for hours.

---

## Other Context Strategies

### Use agents for expensive research
Instead of reading 10 files into your main context, spawn an Agent to research and return a summary:

```
Agent(subagent_type="Explore", prompt="Find all API routes and summarize their auth requirements")
```

The agent's full context is isolated. You only get the summary back.

### Read specific lines, not whole files
```
Read(file_path="...", offset=45, limit=20)  # Just the function you need
```

### Prefer Grep over reading
```
Grep(pattern="assignedTo", path="src/", output_mode="content", -C=3)
```

Returns just the matching lines with context, not entire files.

### Parallel tool calls
Make independent tool calls in a single message. This doesn't save context, but it saves round trips and keeps the conversation focused.

---

## Memory vs Context

| | Context | Memory |
|--|---------|--------|
| **Scope** | This conversation only | Persists across conversations |
| **Capacity** | Limited (compresses over time) | Unlimited (file-based) |
| **Use for** | Active work, current task details | Lessons, user prefs, project state |
| **Risk** | Lost on compression | Lost only if files deleted |

**Rule:** If information needs to survive this session, save it to memory. If it's only useful right now, keep it in context.

---

## Signs You're Burning Context

- Re-reading the same files multiple times
- Full `cat` of large files when you only need a function
- Screenshot → read → screenshot → read loops
- Spawning agents for things you could Grep
- Long bash outputs from build commands (pipe to `tail -5`)
