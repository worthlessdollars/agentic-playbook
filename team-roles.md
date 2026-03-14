# Agent Team Roles

How to structure an AI agent team using Paperclip AI. These roles prevent the most common failure mode: tunnel vision, where everyone's building features but nobody's asking "does the app actually work?"

---

## Core Roles

### CEO
**Focus:** Priorities, budget, milestone tracking

The CEO's job is to say "no" to the right things. When Engineer-1 wants to optimize the QR code and Engineer-2 wants to add dark mode, the CEO says "login is broken — that's the only priority."

- Owns the backlog ordering
- Monitors token budget (auto-pauses at 100%, conservative at 80%)
- Escalation point for blocked work
- Signs off on "done" for milestones

### CTO
**Focus:** Architecture, code review, spec adherence

The CTO ensures the codebase stays coherent as multiple agents touch it. Without this role, you get three different auth patterns, two ORMs, and a test suite that tests the wrong things.

- Reviews PRs and architectural decisions
- Ensures specs (OpenSpec) are followed, not just vibes
- Manages tech debt — says "fix this now" vs "track it for later"
- Owns the testing strategy

### PM / Business Analyst
**Focus:** User needs → tasks, acceptance criteria

The PM translates "the app feels broken" into "after login, the /my page makes 3 API calls that all return 401 because the session cookie isn't being forwarded." This role was the most painful absence in our early sessions.

- Writes acceptance criteria before work begins
- Validates features against actual user flows
- Manages OpenSpec proposals and change lifecycle
- First to test on real devices

### Senior Engineer (Backend)
**Focus:** API routes, data layer, business logic, core bug fixes

- Owns the database schema and migrations
- Implements API endpoints and server-side logic
- Debugs data flow issues (the "loading" bugs)
- Writes integration tests

### Frontend Engineer
**Focus:** UI components, responsive design, phone/TV layouts

- Implements pages and components
- Handles client-side state and data fetching
- PWA support, responsive breakpoints
- Writes e2e visual tests

### DevOps
**Focus:** Deployment, infrastructure, CI/CD

- macOS kiosk setup (LaunchAgents, app bundles)
- Build pipelines and test automation
- Backup strategies (SQLite snapshots)
- Environment management (PATH, nvm, ports)

### QA / Test Engineer
**Focus:** TDD enforcement, cross-device testing, regression prevention

- Writes failing tests BEFORE features are implemented
- Runs the full suite after every change
- Cross-device verification (TV, phone, desktop)
- Screenshot-based visual regression
- Owns the test infrastructure (Vitest config, helpers, fixtures)

### Security
**Focus:** Auth review, OWASP checks, threat modeling

- PIN storage audit (bcrypt cost, timing attacks)
- Session management (token entropy, expiry, cookie flags)
- Network exposure (local-only enforcement, CORS)
- Input validation at system boundaries
- Dependency vulnerability scanning

---

## Team Topologies

### Solo Project (1-2 agents)
```
You (human) → Senior Engineer + QA (combined)
```
The human acts as CEO/PM. One agent does implementation and testing.

### Small Team (3-4 agents)
```
CEO → CTO
      ├── Engineer (full-stack)
      └── QA
```
CTO reviews, engineer builds, QA validates.

### Full Team (6-8 agents)
```
CEO → CTO ──→ PM/BA
      ├── Senior Engineer (backend)
      ├── Frontend Engineer
      ├── DevOps
      ├── QA
      └── Security
```
Each role has a clear lane. PM writes tasks, engineers build, QA validates, security audits.

---

## Anti-Patterns

| Anti-Pattern | What Happens | Fix |
|-------------|-------------|-----|
| No PM | Engineers decide priorities → wrong things get built first | Add PM role, or human acts as PM |
| No QA | Features declared "done" without testing → bugs compound | Dedicated QA, or TDD enforcement in CTO role |
| No CTO | Inconsistent patterns, no code review → tech debt spiral | CTO reviews all PRs before merge |
| Everyone's an engineer | All building, nobody coordinating → duplicate work, conflicts | Clear role separation |
| Over-staffed | More agents than tasks → wasted budget on coordination overhead | Start small, add roles when bottlenecked |

---

## First Sprint Template

When starting a new project, assign work in this order:

1. **PM:** Create task backlog from specs, define acceptance criteria
2. **QA:** Write failing tests for the core user flow
3. **Senior Engineer:** Fix the core flow until QA's tests pass
4. **Frontend Engineer:** Implement the primary UI (phone/desktop)
5. **DevOps:** Set up deployment pipeline
6. **Security:** Audit auth and network exposure
7. **CTO:** Review all of the above
8. **CEO:** Verify priorities are right, adjust for next sprint
