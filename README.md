# Agentic Playbook

A battle-tested guide for building software with AI agent teams. Born from real sessions — the wins, the wasted tokens, and everything in between.

This isn't theory. Every lesson here came from shipping (or failing to ship) real features with Claude Code, OpenSpec, and Paperclip AI.

## What's Inside

| File | What It Covers |
|------|---------------|
| [best-practices.md](best-practices.md) | The 10 rules we learned the hard way |
| [team-roles.md](team-roles.md) | How to structure an AI agent team that actually works |
| [openspec-reference.md](openspec-reference.md) | Spec-driven development workflow |
| [context-management.md](context-management.md) | Keeping your context window alive |
| [session-handoff.md](session-handoff.md) | How to end a session so the next agent can pick up cleanly |

## The One Rule That Matters Most

**Core functionality before polish.** If login is broken, don't fix the QR code size. If the API returns errors, don't write CSS. If the user can't complete the primary flow, nothing else matters.

We learned this by doing the opposite.

## Quick Start

If you're kicking off a new agentic project:

1. Install the context-mode plugin to extend your effective session length
2. Set up OpenSpec for spec-driven development
3. Stand up a Paperclip team with the roles in [team-roles.md](team-roles.md)
4. Follow the practices in [best-practices.md](best-practices.md) — especially #1

## Origin

Built during the FamilyHub project — a household chore tracker with a TV kiosk dashboard. Two Claude Code sessions, 6 parallel agent batches, 277 tests, and a humbling number of lessons about what matters when you're burning tokens.

Created by a human (Justin) and an AI (Claude Opus 4.6) who learned to work together by getting things wrong first.

---

*"Measure twice, cut once. But if you're an AI agent, measure three times — you can't hold the ruler."*
