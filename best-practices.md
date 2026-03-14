# Best Practices for Agentic Development

Ten rules accumulated from real sessions. Project-agnostic — apply these everywhere.

---

## 1. Core Before Polish

Get the primary user flow working end-to-end before touching anything cosmetic.

**The anti-pattern:** Iterating on QR code pixel sizes while the login flow returns "loading" forever.

**The test:** Can a real human, on a real device, complete the core task? If no, that's the only priority.

---

## 2. Test-Driven Development

Write a failing test BEFORE implementing. Not after. Not "I'll add tests later."

```
1. Write the test (it fails)
2. Implement the fix
3. Test passes
4. Screenshot if visual
5. NOW it's done
```

Tests written after the fact just confirm what you already built. Tests written before the fact define what "done" means.

---

## 3. Verify Actual System State

Never assume what's installed, where binaries live, or what apps exist.

```bash
# Before hardcoding paths
which node                    # Not /usr/local/bin/node — maybe ~/.nvm/...
ls /Applications/             # Chrome might not exist
lsof -i :3000                 # Is something already running?
ipconfig getifaddr en0        # What's the actual local IP?
```

**Rule of thumb:** If your script references a path, verify it exists first.

---

## 4. Cost/Benefit Awareness

Some tasks are expensive for agents and trivial for humans. Know the difference.

### High ROI (let agents do these)
- Business logic, API routes, schema design
- Test scaffolding and boilerplate
- Parallel research across large codebases
- Batch code generation
- Database migrations

### Low ROI (let humans do these)
- CSS pixel-tweaking (the rebuild → screenshot → tweak → repeat loop is brutal)
- Visual verification on physical devices
- Browser DevTools debugging
- "Does this look right?" decisions

---

## 5. Client vs Server Rendering

In Next.js (and similar frameworks), `'use client'` components don't exist in server-rendered HTML.

**Broken test:**
```typescript
const html = await (await fetch('/dashboard')).text();
expect(html).toContain('fixed'); // FAILS — client component isn't in SSR output
```

**Working test:**
```typescript
// Test the API the client component calls
const res = await fetch('/api/qrcode');
expect(res.status).toBe(200);

// Or check the component is referenced
expect(html).toContain('DashboardFooter'); // Component name in chunk reference
```

---

## 6. Git Discipline

- **New commits, not amends** — unless explicitly asked
- **Never force push main** — without explicit approval
- **Stage specific files** — `git add .` catches `.env`, credentials, binaries
- **Check identity requirements** — some repos need generic author info
- **Commit messages explain WHY**, not what — the diff shows the what

---

## 7. Don't Declare Done

The agent doesn't decide when something is done. The user does, on their device.

**Wrong:** "The layout is fixed!" (based on a screenshot of a desktop browser)
**Right:** "I've made the layout changes. Can you check if it looks right on your TV?"

---

## 8. Error Recovery

When something fails, don't retry the same thing. Diagnose first.

```
WRONG: Command failed → sleep 5 → retry → retry → retry
RIGHT: Command failed → check why → try different approach
```

And never use destructive operations as a shortcut:
- Don't `--no-verify` to skip hooks — fix the hook
- Don't `git checkout .` to clear unexpected files — investigate them
- Don't `kill -9` processes without understanding what they are

---

## 9. Parallel When Independent, Sequential When Dependent

```
PARALLEL (no dependencies):
├── Research API docs
├── Read test patterns
└── Check system state

SEQUENTIAL (each depends on prior):
1. Write failing test
2. Implement fix
3. Verify test passes
```

Agent tools support parallel execution. Use it for independent research, but never guess at values that depend on prior results.

---

## 10. Session Handoff

Every session should end with a snapshot that answers:
- What was done? (committed changes)
- What's broken? (known bugs, unverified features)
- What's next? (prioritized by importance)
- What did we learn? (mistakes to avoid repeating)

Save this to persistent memory so the next agent — or the next you — doesn't start from zero.
