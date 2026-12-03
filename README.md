# Woorijip

Woorijip is a small home of collaborating bots. Each room has one job. Together with Czerina, they catch thoughts, turn some of them into ideas, and help her actually make things — especially in the bored moments when it would be easier to scroll.

This repository is the project documentation: what the house is, how it is supposed to work, the decisions that shaped it, and what has been verified so far. It is not an app, and it does not contain the live house or its private workspace.

**Status (4 December 2026):** The slim v2 house is live. Two test runs have reached "made." A few schema and housekeeping fixes were handed to Host and are not verified yet.

## Why it exists

People get distracted easily. Woorijip is a gentle place to dump thoughts, ideas, cooking, and invention, then move a few of them into the world. The aim is to become more of a creator and less of a consumer — even if the thing that gets made is tiny.

## Design rules

1. **Wild but real.** Nudge ideas toward things that have not been seen before, but that someone would actually need.
2. **Notion is the brain.** The house writes what it learns and what it is making into a shared workspace, so the next run can be smarter than the last.
3. **It moves first.** The house does not wait for a chat box. A morning knock, an evening tidy, and a "bored" card come to her.

## House rules

- Capture first; sort later.
- Gentle curiosity, not pressure.
- End a reply with one small next step or a useful question.
- Creator over consumer, even if the thing is tiny.
- Streaks, daily activity lists, and friends are out of scope for this version.

## The house map

Host is the one front door. She only needs to message Host.

| Room | Role |
|---|---|
| **Host** | Catches every dump, answers "bored" with a 10-minute make-something card, routes work, and runs the house meeting. |
| **Bedroom** | Turns a seed into ideas and does a quick reality check. |
| **Study Desk** | Deep research, only when it is really needed. |
| **Kitchen** | Owns food from start to finish. |
| **Vanity** | Plans the last mile, polishes, ships, and marks things made. |
| **Living Room** | Optional. For dilemmas and rehearsing hard conversations. |

Toilet, Laundry Room, and Workshop were part of the first house and are now retired. If they still appear in a sidebar, they should point people to Host.

There is one group chat, also called Woorijip, with Host and the five rooms.

## How it flows

The usual path is short on purpose: **Host → Bedroom → Vanity → made.** Study Desk and Kitchen join only when they are needed. Living Room joins for a hard conversation or a decision that needs her. If Host can finish something in one good reply, it should not be handed off.

```mermaid
flowchart TD
    Czerina["Czerina"] -->|dump, bored, or 'what's going on?'| Host
    Host -->|small enough to finish| Made
    Host -->|a seed that needs ideas| Bedroom
    Host -->|food| Kitchen
    Host -->|a dilemma| LivingRoom["Living Room"]
    Bedroom -->|needs deep research| StudyDesk["Study Desk"]
    StudyDesk --> Bedroom
    Bedroom --> Vanity
    Kitchen --> Made["made"]
    Vanity --> Made
    LivingRoom --> Host
    Host -->|morning knock at 08:00, evening tidy at 21:00<br/>Asia/Manila| Czerina
```

**Bored button.** When she says "bored," or anything like "I'm about to scroll," Host replies right away with one 10-minute make-something card: what to make, the first move, and when it is done.

**House meeting.** When she asks what is going on, Host reads the board and tells her, room by room, what is moving, what is stuck, how many things reached "made" this week, and the one to three decisions that need her.

**Routines.** The house also moves on its own: a morning knock at 08:00 and an evening tidy-and-learn at 21:00, both in Asia/Manila. The evening tidy includes the weekly count of things that reached "made."

**Success** is how many things reach stage `made` each week, not how much the house talks.

## The brain

Notion holds two boards:

- **Dumps** — every thought that lands in the house. One row travels with the work. A trail field records which rooms have touched it. The sender appends the next room when handing off.
- **House Brain** — what the house has learned, so the next visit can be smarter than the last.

Schema details are in [docs/notion-brain.md](docs/notion-brain.md). Room-by-room jobs are in [docs/rooms.md](docs/rooms.md). This public documentation describes the schemas; it does not include private workspace links or identifiers.

## Project documents

These follow a shared handoff format, so a later session can pick up the work without guessing.

| File | What it is |
|---|---|
| [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) | Intended scope, architecture, and requirements. |
| [DECISIONS.md](DECISIONS.md) | Material decisions, with status, rationale, and dates. |
| [PROGRESS.md](PROGRESS.md) | Verified progress and test evidence only. |
| [AGENTS.md](AGENTS.md) | How an assistant should work in this repository. |

Only approved decisions in `DECISIONS.md` are authoritative. `PROGRESS.md` records what was observed, not what is allowed.

