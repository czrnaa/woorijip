# Project Decision Register

**Document Version:** 0.2
**Status:** In use
**Project:** Woorijip
**Last Reviewed:** 2026-12-04
**Maintainer:** Czerina Abendanio

## 1. Purpose

This document records material project decisions, their authority, rationale, alternatives, consequences, and relationships to other decisions.

Use it to preserve decision continuity across development sessions, AI assistants, and project contributors.

This document is not a record of every implementation change, conversation, or Git commit.

## 2. Decision Authority

Every material decision must have one of these statuses:

- **Proposed:** Under consideration; not authoritative.
- **Approved:** Explicitly authorized and currently authoritative within its scope.
- **Rejected:** Considered but not accepted.
- **Superseded:** Previously applicable decision replaced by a subsequent approved decision.

Only approved decisions are authoritative.

A superseded decision remains in the register for historical traceability but no longer governs the affected scope.

An AI recommendation, observed implementation, or newer statement does not automatically constitute approval.

## 3. Decision Register

| ID | Decision | Category | Status | Approval Reference | Record |
|---|---|---|---|---|---|
| DEC-001 | Three design rules: wild but real; Notion is the brain; the house moves first | Product | Approved | Owner direction, 2026-12-04 ("be like this") | [DEC-001](#dec-001--three-design-rules) |
| DEC-002 | First house of eight rooms, later with Host and two group chats | Architecture | Superseded | Built to the owner's first room list; replaced the same day by DEC-003 | [DEC-002](#dec-002--eight-room-house) |
| DEC-003 | Slim v2 house: Host as the one front door, four core rooms, optional Living Room | Architecture | Approved | Owner "GO" on 2026-12-04, after a critique of efficiency | [DEC-003](#dec-003--slim-v2-house) |
| DEC-004 | One group chat for the house | Process | Approved | Included in the approved slim-down ("GO", 2026-12-04) | [DEC-004](#dec-004--one-group-chat) |
| DEC-005 | Success is the weekly count of items that reach `made` | Product | Approved | Included in the approved slim-down ("GO", 2026-12-04) | [DEC-005](#dec-005--success-is-things-that-reach-made) |
| DEC-006 | Streaks, friends, and daily activities stay out of the first build | Product | Approved | Owner's original priority, restated in the slim-down | [DEC-006](#dec-006--defer-streaks-friends-and-daily-activities) |
| DEC-007 | The sender appends the next room to Trail | Process | Approved | Already in the v2 room profiles; confirmed after the 2026-12-04 tests; owner replied "ok" | [DEC-007](#dec-007--the-sender-appends-the-next-room) |

Use stable, sequential identifiers such as `DEC-001`.

Do not reuse identifiers, including those belonging to rejected or superseded decisions.

## 4. Decision Records

### DEC-001 — Three design rules

**Status:** Approved
**Category:** Product
**Proposed Date:** 2026-12-04
**Decision Owner:** Czerina Abendanio
**Approval Date:** 2026-12-04
**Approval Evidence:** Owner shared the three rules and said to "be like this."
**Related Requirements:** FR-002, FR-008, NFR-001
**Related Decisions:** DEC-003, DEC-005

#### A. Context and Problem

The house needed a short, memorable standard for what "good" looks like, beyond a list of rooms.

#### B. Options Considered

| Option | Benefits | Risks / Trade-offs |
|---|---|---|
| A — The three rules as the design standard | Clear, easy to apply in every room | Needs care not to turn them into pressure |
| B — No written design standard, only room jobs | Faster to start | Rooms drift; "why" gets lost |

#### C. Proposed or Approved Decision

Adopt three design rules:

1. **Wild but real.** Never seen it. Someone needs it.
2. **Notion is the brain.** Run 2 is smarter than run 1.
3. **It moves first.** A trigger or routine, not only a chat box.

**Scope:** The whole house, including room behavior, Notion boards, and routines.

**Conditions:** N/A

#### D. Rationale

The owner set these as the standard she wanted the house to follow. They keep the work inventive, cumulative, and proactive.

#### E. Consequences and Risks

**Expected Benefits**
- Rooms share a common aim, not just a task list.

**Trade-offs / Limitations**
- "Wild but real" should stay an invitation, not a gate that blocks ordinary useful ideas.

**Risks and Mitigations**
- Routines could feel like pressure. Mitigation: keep the tone gentle; no streaks.

**Affected Components**
- Room roles, Dumps and House Brain, morning and evening routines, bored card.

#### F. Verification and References

**Acceptance Criteria:** AC-001, AC-003, AC-004

**Evidence:** TEST-001, TEST-002 (flow and bored card). Weekly `made` count in the evening tidy is not independently verified.

**Implementation Status:** Implemented

**Verification Status:** Partially Verified

#### G. Approval and Change History

| Date | Event | Authority / Evidence | Notes |
|---|---|---|---|
| 2026-12-04 | Proposed and approved | Owner: "be like this," with the three rules | Same-day founding decision |

### DEC-002 — Eight-room house

**Status:** Superseded
**Category:** Architecture
**Proposed Date:** 2026-12-04
**Decision Owner:** Czerina Abendanio
**Approval Date:** 2026-12-04
**Approval Evidence:** Owner asked to make the house happen and supplied the first room list; roles were later rewritten for distinctness, and Host was added as admin.
**Related Requirements:** Superseded by FR-001 through FR-006
**Related Decisions:** Superseded by DEC-003; related to DEC-004

#### A. Context and Problem

The first design needed a room for each kind of work: intake, ideas, research, food, finishing, decisions, housekeeping, and building.

#### B. Options Considered

| Option | Benefits | Risks / Trade-offs |
|---|---|---|
| A — Eight specialized rooms | Clear job titles | Too many doors; overlapping paths; a bored moment has to choose a room |
| B — A smaller house from the start | Less friction | Some jobs have to be combined |

#### C. Proposed or Approved Decision

*(No longer authoritative.)* The first house had eight rooms: Toilet (intake), Bedroom (ideas), Study Desk (reality check and research), Kitchen (food), Vanity (polish and ship), Living Room (decisions and hard conversations), Laundry Room (housekeeping), and Workshop (build the plan). Host was later added as an admin to organize the bots. Two group chats were used at first because a chat has a member limit, then they were replaced by one six-member chat that did not include the assisting coordinator.

**Scope:** Room list, group chats, and handoff paths in the first build.

**Conditions:** N/A

#### D. Rationale

The owner wanted each bot to have its own work and to collaborate with the others and with her, "that's why it's Woorijip or Home." The eight rooms matched that first picture. After a trial, she asked for brutal honesty about efficiency, and the design was judged too heavy for the bored moment.

#### E. Consequences and Risks

**Expected Benefits**
- Distinct jobs on paper.

**Trade-offs / Limitations**
- Too many doors and hops. Housekeeping and intake were separate from the front door. Workshop and Vanity split planning from finishing.

**Risks and Mitigations**
- Friction in the exact moment the house is meant to help. Mitigation: superseded by the slim house the same day.

**Affected Components**
- All first-build room roles and the two early group chats.

#### F. Verification and References

**Acceptance Criteria:** A dump could still reach `made` on the old path.

**Evidence:** TEST-001 reached `made` ("Made Instead"), with trail, naming, and retired-room filing issues.

**Implementation Status:** Implemented, then retired

**Verification Status:** Partially Verified, then superseded

#### G. Approval and Change History

| Date | Event | Authority / Evidence | Notes |
|---|---|---|---|
| 2026-12-04 | Approved for the first build | Owner's room list and "let's make it happen" | Host and distinct roles added the same day |
| 2026-12-04 | Superseded | Owner "GO" on the slim-down | See DEC-003 |

### DEC-003 — Slim v2 house

**Status:** Approved
**Category:** Architecture
**Proposed Date:** 2026-12-04
**Decision Owner:** Czerina Abendanio
**Approval Date:** 2026-12-04
**Approval Evidence:** Owner said "GO" after a critique that recommended slimming the house.
**Related Requirements:** FR-001 through FR-006
**Related Decisions:** Supersedes DEC-002; includes DEC-004 and DEC-005

#### A. Context and Problem

The eight-room house was hard to use in a bored moment. Jobs overlapped, and she had to know which door to open. The house needed a single front door and a shorter path to `made`.

#### B. Options Considered

| Option | Benefits | Risks / Trade-offs |
|---|---|---|
| A — Keep all eight rooms plus Host | No retirement work | The friction stays |
| B — Slim to Host plus four core rooms, with Living Room optional | One door, fewer hops, clearer jobs | Retired rooms linger until she deletes them; some option lists stay messy |

#### C. Proposed or Approved Decision

The house is:

- **Host** — the one front door: catch, bored card, routing, house meeting, housekeeping.
- **Bedroom** — ideas and a quick reality check.
- **Study Desk** — deep research only when it is really needed.
- **Kitchen** — food, start to finish.
- **Vanity** — last-mile plan, polish, ship, mark `made`.
- **Living Room** — optional, for dilemmas and rehearsing hard conversations.

Toilet, Laundry Room, and Workshop are retired. Their old jobs move to Host or Vanity. Retired rooms should redirect to Host. The usual path is Host, then Bedroom, then Vanity, then made.

**Scope:** Room list, front door, handoff path, and retirement of three rooms.

**Conditions:** Living Room stays in the house but is not on the usual path.

#### D. Rationale

A bored moment cannot survive a maze. One door, four core rooms, and an optional fifth is small enough to move, and still covers ideas, research, food, finishing, and hard conversations.

#### E. Consequences and Risks

**Expected Benefits**
- Less choice at the door. A shorter path to `made`.

**Trade-offs / Limitations**
- Retired bots may remain in the sidebar until she deletes them. Notion option lists may still show retired rooms.

**Risks and Mitigations**
- Retired rooms might still hold or label work. Mitigation: redirect them to Host; sweep their rows before or after retirement (an open follow-up from TEST-002).

**Affected Components**
- All room roles, the group chat, Dumps Room and With options, House Brain Room options.

#### F. Verification and References

**Acceptance Criteria:** AC-001, AC-002, AC-003

**Evidence:** TEST-002 reached `made` ("Rest Day Treaty") in about three minutes on the Host → Bedroom → Vanity path, after a bored card from Host.

**Implementation Status:** Implemented

**Verification Status:** Partially Verified (path works; schema cleanups from the test are not verified)

#### G. Approval and Change History

| Date | Event | Authority / Evidence | Notes |
|---|---|---|---|
| 2026-12-04 | Proposed | Critique of the first house's efficiency | Slim-down plan presented to the owner |
| 2026-12-04 | Approved | Owner: "GO" | v2 roles and one group chat were stood up the same day |

### DEC-004 — One group chat

**Status:** Approved
**Category:** Process
**Proposed Date:** 2026-12-04
**Decision Owner:** Czerina Abendanio
**Approval Date:** 2026-12-04
**Approval Evidence:** Part of the slim-down the owner approved with "GO."
**Related Requirements:** N/A
**Related Decisions:** DEC-003

#### A. Context and Problem

The first build used two group chats because a chat can hold only a limited number of members. That was confusing in the sidebar.

#### B. Options Considered

| Option | Benefits | Risks / Trade-offs |
|---|---|---|
| A — Two chats, split by room | Fits a member cap with a larger house | Looks messy; unclear where to talk |
| B — One chat with Host and the five remaining rooms | One place for the house | The cap still limits future rooms |

#### C. Proposed or Approved Decision

There is one group chat, named Woorijip, with Host and the five rooms. In that chat, a room answers only when it is named or the post is clearly its job, and it keeps the reply short.

**Scope:** House group chat membership and behavior.

**Conditions:** Stay within the platform member cap.

#### D. Rationale

One home should have one common room. The slim house makes that possible.

#### E. Consequences and Risks

**Expected Benefits**
- A single place to see the house together.

**Trade-offs / Limitations**
- Adding more rooms later would hit the member cap again.

**Risks and Mitigations**
- Old chats may still appear until she deletes them from the sidebar.

**Affected Components**
- Group chat membership; room instructions for when to speak.

#### F. Verification and References

**Acceptance Criteria:** One Woorijip chat exists with Host and the five rooms.

**Evidence:** The v2 setup created that chat. This register does not include a separate inspection of sidebar state after the owner was asked to delete the old chats.

**Implementation Status:** Implemented

**Verification Status:** Partially Verified

#### G. Approval and Change History

| Date | Event | Authority / Evidence | Notes |
|---|---|---|---|
| 2026-12-04 | Approved | Owner "GO" | Replaced the two earlier chats |

### DEC-005 — Success is things that reach `made`

**Status:** Approved
**Category:** Product
**Proposed Date:** 2026-12-04
**Decision Owner:** Czerina Abendanio
**Approval Date:** 2026-12-04
**Approval Evidence:** Part of the slim-down the owner approved with "GO."
**Related Requirements:** FR-006, FR-008
**Related Decisions:** DEC-001, DEC-003, DEC-006

#### A. Context and Problem

Without a finish line, the house could talk a lot and still not help her create. Streaks and daily activity counts were rejected as the measure, because they add pressure.

#### B. Options Considered

| Option | Benefits | Risks / Trade-offs |
|---|---|---|
| A — Streaks or daily activity counts | Familiar habit design | Pressure; out of scope for the first build |
| B — Weekly count of items that reach `made` | Measures making, not chatter | A quiet week can look like failure if the tone is not gentle |

#### C. Proposed or Approved Decision

Success is how many things reach stage `made` each week, not how much the house talks. Host reports that count in the house meeting, and the evening tidy includes it.

**Scope:** How the house measures success; house meeting and evening tidy content.

**Conditions:** Keep the tone gentle. The count is information, not a streak.

#### D. Rationale

The point of the house is to make things, even tiny ones. Counting `made` items keeps every room aimed at a finish line.

#### E. Consequences and Risks

**Expected Benefits**
- A shared finish line for Host, Vanity, and Kitchen.

**Trade-offs / Limitations**
- Some worthwhile talks (Living Room) will not show up in the count.

**Risks and Mitigations**
- The count could start to feel like a streak. Mitigation: DEC-006 keeps streaks out of the product.

**Affected Components**
- House meeting, evening tidy, Vanity and Kitchen finish behavior.

#### F. Verification and References

**Acceptance Criteria:** AC-004

**Evidence:** Pending. The evening tidy and house meeting have not been independently checked for the weekly count after the slim-down.

**Implementation Status:** In Progress (intended in the v2 design; routine prompt updates were planned)

**Verification Status:** Not Verified

#### G. Approval and Change History

| Date | Event | Authority / Evidence | Notes |
|---|---|---|---|
| 2026-12-04 | Approved | Owner "GO" | Weekly `made` count as the success measure |

### DEC-006 — Defer streaks, friends, and daily activities

**Status:** Approved
**Category:** Product
**Proposed Date:** 2026-12-04
**Decision Owner:** Czerina Abendanio
**Approval Date:** 2026-12-04
**Approval Evidence:** Owner's original priority for the first build; kept in the slim-down.
**Related Requirements:** Out of Scope in `PROJECT_CONTEXT.md`
**Related Decisions:** DEC-005

#### A. Context and Problem

Habit products often add streaks, daily checklists, and social loops. The owner asked to keep those out so the house stays gentle.

#### B. Options Considered

| Option | Benefits | Risks / Trade-offs |
|---|---|---|
| A — Include streaks, daily activities, or friends in v1 | More "product" surface | Pressure, distraction, and a larger build |
| B — Leave them out of the first build | Stays gentle and small | Those ideas, if wanted later, need a later decision |

#### C. Proposed or Approved Decision

Streaks, daily activities, and interacting with friends are out of scope for this version.

**Scope:** Product scope for the first and slim house.

**Conditions:** A later approved decision would be required to add any of them.

#### D. Rationale

The house is meant to be a calm place to capture and make, not a streak machine or a social product.

#### E. Consequences and Risks

**Expected Benefits**
- The first build stays small and kind.

**Trade-offs / Limitations**
- No social or streak features.

**Risks and Mitigations**
- A weekly `made` count could quietly become a streak. Mitigation: treat it as a report, not a chain to keep alive.

**Affected Components**
- Product scope; routine and house-meeting tone.

#### F. Verification and References

**Acceptance Criteria:** Those features are absent from room roles and routines.

**Evidence:** Inspection of v2 room roles. No streaks, friend features, or daily activity lists are described there.

**Implementation Status:** Implemented (by exclusion)

**Verification Status:** Partially Verified

#### G. Approval and Change History

| Date | Event | Authority / Evidence | Notes |
|---|---|---|---|
| 2026-12-04 | Approved | Owner's first-build priorities | Restated in the slim-down |

### DEC-007 — The sender appends the next room

**Status:** Approved
**Category:** Process
**Proposed Date:** 2026-12-04
**Decision Owner:** Czerina Abendanio
**Approval Date:** 2026-12-04
**Approval Evidence:** The rule was already written into the v2 room profiles. After the tests, Host reported that this matches the intended rule, and the owner replied "ok" to the follow-up that Host should fix the convention gap.
**Related Requirements:** FR-007
**Related Decisions:** DEC-003

#### A. Context and Problem

TEST-001 showed that rooms did not agree on who writes the next hop on Trail. Some senders pre-wrote the next room; a brief had also said the receiver would add it. That can produce a duplicated hop, such as `> Vanity > Vanity`.

#### B. Options Considered

| Option | Benefits | Risks / Trade-offs |
|---|---|---|
| A — The sender appends the next room before handing off | The trail is complete when the receiver starts work | Senders must remember to update the row first |
| B — The receiver appends its own name on arrival | The receiver always knows it has started | Easy to double-write if the sender already appended |

#### C. Proposed or Approved Decision

The sender appends the next room to Trail, by rewriting the full string as the old value plus ` > NextRoom`. The receiver does not append its own name on arrival.

**Scope:** Every handoff of a Dumps row.

**Conditions:** Do not append the same room twice in a row.

#### D. Rationale

One writer per hop avoids a race and a doubled name. TEST-002 followed this rule (`Host > Bedroom > Vanity`) and the path was clear.

#### E. Consequences and Risks

**Expected Benefits**
- A readable history of who has held the work.

**Trade-offs / Limitations**
- A missed update makes the trail look like the previous room is still holding it.

**Risks and Mitigations**
- Older briefs or retired rooms may still use the other convention. Mitigation: write the rule once in the house documentation (this register and `docs/notion-brain.md`); Host was asked to align the live house.

**Affected Components**
- All room handoff instructions; the Trail field; House Brain documentation.

#### F. Verification and References

**Acceptance Criteria:** FR-007

**Evidence:** TEST-002 trail was `Host > Bedroom > Vanity`, with each sender appending the next room. TEST-001 had a convention mismatch. Writing the rule into the live House Brain was requested and is not independently verified.

**Implementation Status:** Implemented in v2 room profiles; live House Brain note not verified

**Verification Status:** Partially Verified

#### G. Approval and Change History

| Date | Event | Authority / Evidence | Notes |
|---|---|---|---|
| 2026-12-04 | Written into v2 profiles | Slim-house implementation | Sender appends the next room |
| 2026-12-04 | Confirmed after tests | Host's test report; owner "ok" | Cleanup of the live brain still open |

## 5. Decision Lifecycle

### Proposing a Decision

1. Identify the requirement or problem.
2. Inspect relevant existing decisions and constraints.
3. Evaluate meaningful alternatives and consequences.
4. Record the proposal with Proposed status.
5. Request approval from the appropriate authority.

### Approving a Decision

1. Confirm the decision's scope and conditions.
2. Obtain explicit authorization.
3. Record the approval evidence and date.
4. Change the status to Approved.
5. Update affected project context when authorized.

Do not infer approval from silence, implementation, or the absence of objections.

### Rejecting a Decision

1. Record the rejection and supporting rationale.
2. Change the status to Rejected.
3. Preserve the record for future reference.

### Superseding a Decision

1. Identify the existing approved decision.
2. Document the proposed replacement and its implications.
3. Obtain approval for the replacement.
4. Mark the previous decision Superseded.
5. Link both records and update affected authoritative context.

Do not silently overwrite or delete historical decisions.

## 6. Conflicts and Reconciliation

When decisions conflict:

1. Identify the conflicting records and their authority.
2. Inspect applicable canonical policies and project requirements.
3. Determine whether either decision is obsolete, superseded, or outside its approved scope.
4. Preserve applicable security and permission boundaries.
5. Report unresolved conflicts and recommend reconciliation.
6. Obtain approval before changing authoritative decisions.

A newer decision is not automatically more authoritative.

Observed implementation is descriptive evidence, not automatic authorization to change requirements.

## 7. Relationship to Other Context Files

### PROJECT_CONTEXT.md

Contains current project objectives, approved requirements, intended architecture, and constraints.

### PROGRESS.md

Contains implementation progress, execution evidence, verification results, blockers, and next authorized actions.

Do not duplicate detailed execution logs in this register.

### Canonical Workspace Policies

Workspace-wide policy files, when available in the working environment, are kept outside this public repository. Verify them there before consequential work. Project decisions must not silently override them.

## 8. Maintenance Rules

- Record material decisions, not trivial implementation details.
- Keep decision identifiers stable.
- Preserve rationale, consequences, and approval evidence.
- Never silently change approved decisions.
- Do not treat proposed or rejected decisions as requirements.
- Retain superseded decisions for traceability.
- Link related requirements and progress evidence where useful.
- Update the register after authorized decision changes.
- Do not invent missing approvals, historical decisions, or implementation evidence.
- Avoid storing credentials or unnecessary sensitive personal information.

**Maintenance Rule:** This register establishes decision authority only when supported by actual approval evidence. It does not prove that an approved decision has been implemented or verified.
