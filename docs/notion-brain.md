# Notion as the brain

Woorijip keeps its memory and its work-in-progress in Notion, so each visit can be smarter than the last. This page describes the boards and their fields. It does not include private workspace links or identifiers.

A room should look up what the house already knows before it replies, and should write a new learning when an exchange teaches it something new about Czerina. If that learning already exists, the room should raise its confidence instead of adding a duplicate. The lookup itself is not something the room needs to mention to her.

## Dumps

Every thought that lands in Woorijip. Capture first, sort later, then make something when she is ready.

One row travels with a piece of work from catch to `made` (or `parked`). Rooms update that same row when they hand it on.

### Properties

| Property | Type | Purpose |
|---|---|---|
| Name | Title | A short name for the dump or the thing being made. |
| Room | Select | The closest fitting room for the seed. |
| Type | Select | `idea`, `task`, `decision`, `note`, `recipe`, or `research`. |
| Status | Select | `captured`, `sorted`, or `made`. |
| Captured | Date | When the dump was caught. |
| Tags | Multi-select | Optional labels. |
| Next step | Text | The next small move. |
| Stage | Select | Where the work is in the house flow. |
| With | Select | Who is holding the row right now: a room, or Czerina. |
| Handoff note | Text | A short note for the next room, usually two lines. |
| Trail | Text | The path the row has taken, such as `Host > Bedroom > Vanity`. Rewrite the whole string on each handoff. |
| Wild but real | Checkbox | Whether the idea is something not seen before that someone would actually need. |
| Who needs it | Text | Who would actually need this. |
| Revisit on | Date | For seeds worth coming back to. |

### Stage values

`caught` → `idea` → `checked` → `planned` → `cooking` or `polishing` → `made`

`parked` is used when a seed is deliberately set aside, after asking her first.

`cooking` is Kitchen's in-progress stage. `polishing` is Vanity's.

### Room and With options

The live option lists still include rooms from the first house. As inspected on 4 December 2026:

- **Room** includes Host, Bedroom, Study Desk, Kitchen, Vanity, and Living Room, and still includes the retired options Toilet, Workshop, and Laundry Room.
- **With** is a select for the room or person holding the row, including Czerina. During the slim-house test the same day, Host was not yet an option, so the catch step could not set "With Host." A fix was handed to Host and is not verified in [PROGRESS.md](../PROGRESS.md). The option list was not fully re-read after that test because the schema fetch was truncated mid-list.

A cleanup that is still open: add Host to With if it is missing, consider dropping retired room options, always set Room on catch, and rename a row to its final name when it is marked `made`.

### Views

These views were set up with the house. This documentation pass did not independently re-list them from the workspace.

- **Seeds** — captured dumps waiting to be turned into something.
- **By Room** — grouped by Room.
- **By Status** — grouped by Status.
- **House flow** — grouped by Stage.
- **Who has it** — grouped by With.

### Trail convention

The **sender** appends the next room before handing off. Example: a row whose trail is `Host` becomes `Host > Bedroom` when Host sends it to Bedroom, then `Host > Bedroom > Vanity` when Bedroom sends it to Vanity.

Do not add a room to the trail twice in a row. The receiver does not append its own name on arrival.

## House Brain

What the house has learned, so the next visit is smarter than the last.

Rooms read the rows for their own room and for the whole house, and they may add a row after an exchange that taught them something new.

### Properties

| Property | Type | Purpose |
|---|---|---|
| Name | Title | The learning, in one line. |
| Room | Select | Which room the learning belongs to, or `Whole house`. |
| Kind | Select | `preference`, `pattern`, `what worked`, `what flopped`, or `open thread`. |
| Learned | Date | When it was learned. |
| Confidence | Select | `hunch`, `seen twice`, or `solid`. |
| Source | Relation to Dumps | Optional link back to the dump that taught this. |

As inspected on 4 December 2026, the Room options are Kitchen, Bedroom, Study Desk, Vanity, Living Room, Host, Whole house, and the retired rooms Toilet, Workshop, and Laundry Room.

## How a row moves

1. Host catches a dump, or logs a bored card, as a new Dumps row at stage `caught`.
2. If the work needs another room, Host updates Stage, With, Handoff note, and Trail, then messages that room.
3. Bedroom, when involved, writes the idea brief, fills Wild but real and Who needs it, sets stage `checked`, and usually hands the row to Vanity.
4. Vanity plans the last mile, polishes, and when she says it is good, sets stage `made`, status `made`, and With Czerina.
5. Kitchen can take a food seed all the way to `made` without a handoff.
6. Learnings land in House Brain, not as a second copy of the dump.

The usual path is Host, then Bedroom, then Vanity, then made.
