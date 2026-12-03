# Project Context

**Project Name:** Woorijip
**Context Version:** 0.2
**Status:** Approved for the v2 slim house
**Last Reviewed:** 2026-12-04
**Project Owner:** Czerina Abendanio
**Project Type:** Automation / AI / Hybrid

## 1. Project Overview

### Problem Statement

Humans are easily distracted. When Czerina has a thought, an idea, a cooking question, or a spark of invention, it is easy to lose it, or to spend the moment scrolling instead of making something. She wants a home that gives gentle brain and emotional exercise, and that helps her become more of a creator and less of a consumer.

### Intended Users

Czerina is the only user of the live house. This documentation repository is also written so a later session, or another assistant helping her, can understand the project without guessing.

### Project Objective

Build a small home of collaborating bots — Woorijip — that catches thoughts first, sorts them later, and helps her finish a few of them. The house should move first, keep its memory in Notion, and nudge ideas toward things that are wild but real.

### Success Criteria

- Things she captures can travel from a raw dump to stage `made`.
- Success is counted as how many items reach `made` each week, not how much the house talks.
- She only needs one front door, Host, including a "bored" card when she is about to scroll.
- The house remembers what it learns, so a later run can be smarter than the last.

## 2. Scope and Requirements

### In Scope

- Host as the single front door, plus Bedroom, Study Desk, Kitchen, Vanity, and an optional Living Room.
- One group chat for the house.
- Notion boards for dumps and for what the house has learned.
- A "bored" shortcut that offers one 10-minute make-something card.
- A morning knock at 08:00 and an evening tidy-and-learn at 21:00, Asia/Manila, including the weekly `made` count in the evening tidy.
- This documentation repository as the version-controlled project record.

### Out of Scope

- Streaks.
- Daily activity lists.
- Interacting with friends.
- Building a standalone application or writing app code in this repository.
- Suggestions that add pressure rather than gentle curiosity.

### Functional Requirements

| ID | Requirement | Status | Acceptance Criterion |
|---|---|---|---|
| FR-001 | Host catches a dump as a Dumps row and replies in one or two lines, then finishes it, leaves it caught, or routes it. | Approved | A new dump appears as a row at stage `caught`, and she receives a short reply. |
| FR-002 | Saying "bored," or the equivalent, returns one 10-minute make-something card: what to make, the first move, and when it is done. | Approved | Host replies immediately with a three-line card and logs a row. |
| FR-003 | The usual path is Host, then Bedroom, then Vanity, then `made`. Study Desk, Kitchen, and Living Room join only when needed. | Approved | A non-food idea can travel that path; food can stay with Kitchen; research and dilemmas can branch. |
| FR-004 | Bedroom offers three angles (safe, weird, wild but real), does a quick reality check, and hands a checked brief to Vanity. | Approved | The row reaches stage `checked` with an idea brief, "Who needs it," and "Wild but real" filled in. |
| FR-005 | Vanity plans only the last mile, polishes in her voice, and marks the row `made` with her when she says it is good. | Approved | Stage and status are `made`, and With is Czerina. |
| FR-006 | Host can run a house meeting: what is moving, what is stuck, the weekly `made` count, and one to three decisions that need her. | Approved | A "what's going on" request gets that briefing. |
| FR-007 | The sender appends the next room to Trail before handing off. | Approved | Trail reads as a single path, with no duplicated hop, such as `Host > Bedroom > Vanity`. |
| FR-008 | Morning knock at 08:00 and evening tidy-and-learn at 21:00, Asia/Manila, with the weekly `made` count in the evening tidy. | Approved | The two routines run on that schedule. Prompt wording after the slim-down is recorded as planned, not independently verified, in `PROGRESS.md`. |

### Non-Functional Requirements

| ID | Category | Requirement | Acceptance Criterion |
|---|---|---|---|
| NFR-001 | Usability | Replies stay warm, short, and low-pressure, and end with one small next step or a useful question. | Spot-check of room replies and test transcripts. |
| NFR-002 | Reliability | Fewer hops are better; a room should finish work itself when one good reply is enough. | Handoffs happen only when another room's job is actually needed. |
| NFR-003 | Privacy | Public documentation must not include private workspace links, identifiers, or unnecessary personal details. | This repository contains schema descriptions, not private links or IDs. |
| NFR-004 | Maintainability | Project context, decisions, and verified progress live in version-controlled Markdown. | The files in this repository stay aligned with approved decisions and observed evidence. |

**Requirement Status:** Use Proposed, Approved, Rejected, or Superseded. Only approved requirements are authoritative.

## 3. Architecture and Technology

### Architecture Overview

Woorijip is a house of chat agents plus a Notion "brain," not a standalone app.

- **Host** is the only front door: catch, bored card, routing, house meeting, and housekeeping.
- **Bedroom, Study Desk, Kitchen, Vanity, and Living Room** each have a single job, described in `docs/rooms.md`.
- **Notion** holds Dumps (work-in-progress) and House Brain (learnings). One Dumps row travels with a piece of work.
- **One group chat** holds Host and the five rooms.
- **Routines** move first: a morning knock and an evening tidy.
- **This GitHub repository** holds the documentation and decision record.

### Technology Stack

| Layer | Technology | Purpose | Decision Status |
|---|---|---|---|
| Frontend | N/A | No application UI. The front door is Host in chat. | Approved |
| Backend | Collaborating chat agents | Each room is a bot with a written role. | Approved |
| Database | Notion (Dumps and House Brain) | Work-in-progress and learnings. | Approved |
| Infrastructure | Chat platform plus scheduled routines | Messaging, group chat, morning knock, evening tidy. | Approved |
| External Services | Notion; occasional web lookup for reality checks and research | The brain, plus sources for Bedroom and Study Desk. | Approved |
| Documentation | This GitHub repository (Markdown) | Canonical project record for the house design. | Approved |

### Data Flow

Czerina messages Host (or says she is bored, or asks what is going on). Host writes a Dumps row and either finishes the work, leaves it caught, or hands the same row to one room. That room updates the row and, if needed, hands it on. Vanity or Kitchen marks it `made`. Learnings are written to House Brain. Routines may bring a seed back to her later.

See `docs/notion-brain.md` and the flow diagram in `README.md`.

### External Dependencies

- Notion, for Dumps and House Brain.
- The chat platform that hosts the bots, the group chat, and the routines.
- Web search, when Bedroom does a quick reality check or Study Desk does deep research.

### Architecture References

- `README.md` — house map and flow diagram.
- `docs/rooms.md` — each room's job.
- `docs/notion-brain.md` — board schemas.
- `DEC-001`, `DEC-003`, `DEC-007`.

Do not treat an observed implementation as approval to change intended architecture.

## 4. Constraints and Risk Boundaries

### Technical Constraints

- A group chat can hold a limited number of members, which is one reason the house was slimmed to Host plus five rooms.
- Retired bots cannot always be deleted by another bot; they remain until she removes them, and they should redirect to Host.
- Long Notion pages can be truncated when a bot reads them, so important context should also live in short fields such as Handoff note and Next step.
- The Dumps option lists still include retired rooms, and With may still be missing Host. Those cleanups are open.

### Resource Constraints

- **Budget:** Not specified.
- **Timeline:** The first house was asked for on a short personal timeline ("let's make it happen in 5 hours") and was slimmed the same day, 4 December 2026.
- **Development Capacity:** Czerina, with assisting bots.

### Security and Privacy

- This public repository must not contain Notion URLs or identifiers, bot or chat identifiers, credentials, or unnecessary personal or health details.
- House Brain and Dumps may hold personal preferences. They stay in her private workspace, not in this repo.
- Assistants working in this repository should not promote private workspace data into public files.

### Known Risks

| Risk | Impact | Mitigation | Status |
|---|---|---|---|
| Too many doors or hops, so the bored moment is lost | High | Slim house; Host as the only front door; fewer hops preferred. | Mitigated by DEC-003; keep watching in use. |
| Schema drift (missing Host, retired room options, stale row names) | Medium | Host housekeeping and the open fixes in `PROGRESS.md`. | Open |
| Rooms disagree on trail or naming conventions | Medium | DEC-007: the sender appends the next room; finishers should rename the row. | Open (rule approved; cleanup not verified) |
| Long Notion rows get cut off when a bot reads them | Medium | Keep handoff notes short; consider trimming long rows. | Open |
| Public docs accidentally include private identifiers | High | Review files before committing; schema descriptions only. | Mitigated in this repository's starting set |

Risk acceptance or changes to approved security boundaries require appropriate authorization.

## 5. Acceptance and Verification

### Project-Level Acceptance Criteria

| ID | Criterion | Verification Method | Evidence Reference |
|---|---|---|---|
| AC-001 | A dump can travel through the house and reach stage `made`. | Demonstration | TEST-001, TEST-002 in `PROGRESS.md` |
| AC-002 | The slim path Host → Bedroom → Vanity can complete in a short handoff chain. | Demonstration | TEST-002 |
| AC-003 | A "bored" request produces a concrete 10-minute card and a logged row. | Demonstration | TEST-002 |
| AC-004 | Weekly success is visible as a count of items that reached `made`. | Inspection of the evening tidy / house meeting | Not Verified |

### Quality Expectations

**Engineering Mode:** Portfolio documentation of a personal working system.

The live house should be reliable enough for daily personal use: short replies, clear handoffs, and an honest board. This repository should stay readable, current, and free of private identifiers. Tests recorded here are demonstrations of the live house, not automated application tests.

### Verification Boundaries

A passing test supports only the claim it actually tests.

Record actual test executions and implementation verification in `PROGRESS.md`. Do not represent planned tests as completed evidence.

## 6. Context Authority and References

### Canonical Workspace Policies

Czerina keeps workspace-wide collaboration and engineering policies in a separate, private configuration bundle. Those files are not copied into this public repository.

When they are available in the working environment, treat them as higher-level guidance. Project decisions in this repository must not silently override them.

### Project Context Files

- `PROJECT_CONTEXT.md` — Objectives, requirements, architecture, and constraints.
- `DECISIONS.md` — Decision status, rationale, and consequences.
- `PROGRESS.md` — Verified progress, blockers, and next authorized actions.
- `AGENTS.md` — How an assistant should work in this repository.
- `README.md` — Public front page of the project.
- `docs/rooms.md` and `docs/notion-brain.md` — Room jobs and board schemas.

### Supporting Evidence

- Live house test runs on 2026-12-04, recorded in `PROGRESS.md`.
- Room role descriptions as of the v2 slim house, summarized in `docs/rooms.md`.
- Notion schemas inspected on 2026-12-04, described without private identifiers in `docs/notion-brain.md`.

### Authority Rules

- Approved requirements and decisions define intended behavior.
- Source code, logs, and execution results provide evidence of observed behavior.
- Observed implementation does not automatically supersede approved requirements.
- Proposed changes are not authoritative until approved.
- Resolve material conflicts before affected consequential actions.
- Do not assume inaccessible context has been inspected or synchronized.

## 7. Optional Specialized Context

### C. AI / Machine Learning

- **AI Capability:** Collaborating chat agents, each with a distinct room role, help Czerina capture, think, research, cook, decide, and finish work.
- **Model or Provider:** The live house is a set of chat agents on her existing assistant platform. This repository does not pin a model.
- **Input and Output Contracts:** A dump, a "bored" request, a house-meeting request, or a handoff note in; a short reply to her, plus a Dumps row update, out. Learnings may be written to House Brain.
- **Evaluation Criteria:** Items reaching `made` each week; short, useful replies; handoffs that do not stall.
- **Human Oversight:** Czerina chooses among idea angles, confirms when something is good enough to mark `made`, and is asked before dead ends are parked. Host surfaces one to three decisions that need her.
- **Cost and Privacy Constraints:** Keep hops few so the house does not talk more than it makes. Do not publish private workspace data, identifiers, or unnecessary personal details in this repository.

### D. Automation / Workflow

- **Trigger:** A message to Host (including "bored" or a house-meeting request); a handoff from one room to another; a morning routine at 08:00 and an evening routine at 21:00, Asia/Manila.
- **Workflow Stages:** Catch (`caught`) → idea work (`idea` / `checked`) → last mile (`planned` / `cooking` / `polishing`) → `made`, or `parked` if she agrees to set it aside.
- **Integrations:** Notion Dumps and House Brain; the house group chat; scheduled routines.
- **Failure Handling:** If a room is unsure, it asks Host. Retired rooms must pass dumps to Host. Open schema issues (missing Host on With, empty Room on catch, unread long pages) are tracked in `PROGRESS.md`. Automatic retries are not specified.
- **Idempotency / Duplicate Prevention:** Host housekeeping merges duplicate dumps and duplicate House Brain learnings, raising confidence instead of adding a second copy of the same learning.
- **Human Approval Points:** Pick or mix Bedroom's angles; confirm a finish before Vanity marks `made`; ask before parking a dead end; house-meeting decisions that need her.

## 8. Context Maintenance

Update this document when approved project objectives, scope, requirements, architecture, or constraints change.

- Obtain approval before changing authoritative project information.
- Record material decisions and their rationale in `DECISIONS.md`.
- Record implementation progress and verification evidence in `PROGRESS.md`.
- Keep descriptive implementation evidence separate from approved intent.
- Do not record speculative assumptions as established project facts.
- Avoid duplicating detailed logs or historical decisions.
- Identify stale or conflicting context and recommend safe reconciliation.

**Maintenance Rule:** This document describes the project's intended and approved context. It is not proof that the implementation satisfies those requirements.
