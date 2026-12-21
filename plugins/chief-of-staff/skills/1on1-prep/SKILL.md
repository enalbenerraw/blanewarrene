---
name: 1on1-prep
description: Prep a private brief before a 1:1, built around the person rather than their status. Pulls what you owe them from the ledger, what they flagged on their own status page, your threads since the last meeting, their prior brief and its outcome, calendar signals like PTO, and the growth topic that is due. Saves one page per meeting in the Notion 1:1 Briefs database.
when_to_use: Trigger on "/chief-of-staff:1on1-prep <name>", "prep me for my 1:1 with <name>", "prep my 1:1s today", "1:1 prep for this week", or a request to get ready for a one-on-one meeting.
---

# 1:1 Prep

One brief per meeting. **The person is the spine, not the task list.** The 1:1 belongs to the
person the owner is meeting: how they are, what is going well and what is in the way, and how
they are growing. The brief helps the owner listen and follow through. It is not a status
review. Status belongs on the person's own status page, and "what does Priya owe me" is a
ledger query.

Read `../../references/conventions.md` and load the config as `../../references/config.md`
describes. Query patterns are in `../../references/sources.md`.

## Hard rules

1. **One page per brief in 1:1 Briefs,** nowhere else. If a page for the same person and meeting
   date exists, update it.
2. **Sources:** the owner's own threads with this person, both directions. Never third-party
   messages. Meeting transcripts only if the owner asks in the session.
3. **No status review.** What they owe the owner, sprint progress and deliverables stay out. The
   only status that enters is what the person flagged for discussion, or decisions they need
   from the owner, on their status page.
4. **Private items** appear only as `a private item ([ID](row url))`. Personnel judgment,
   compensation and assessments never appear, even as agenda suggestions.
5. **No invented facts.** Every line traces to the ledger, a message, a calendar entry or a
   prior brief. Unknowns become `TODO`.
6. **Ledger changes are proposals.** Apply one only when the owner confirms in the session, then
   set `Last touched by: Me`.

## Steps

1. **Resolve who.** A named person; or for "today", every 1:1 today and tomorrow; or for "this
   week", every 1:1 through Friday. A 1:1 is defined in `sources.md`.
2. **Read, in parallel:**
   - **Commitments:** only rows the owner owes this person (`Direction: I owe`) that are not
     Done or Dropped, plus any closed since the last 1:1 so the owner can say they are done.
   - **Their status page:** the People row's `Status page`, if set. Take only items flagged for
     discussion and decisions needed from the owner. If none is set, say so in one line.
   - **Prior briefs:** the newest three for this person, with their `Outcome`. Use them for what
     came up last time, the running growth topic, and which growth slots happened recently.
   - **People `Notes`:** context only. Never quote it.
3. **Pull live sources** for the window since the last 1:1 (or 7 days if there is none):
   calendar (next meeting time, their out-of-office, meetings you share before the 1:1), chat
   DMs with them, mail threads with them.
4. **Pick the growth slot.** Default: the running skill or stretch topic. First 1:1 of the
   month: career direction. Monthly: feedback both ways ("What should I start, stop or keep
   doing?"). Quarterly: a stay conversation (what keeps you here, what would make you look
   elsewhere) and "Is this 1:1 useful?" Say if a slot is overdue.
5. **Write the brief** (template below) and save it:
   - `Name`: `YYYY-MM-DD · Full Name` (meeting date). `Person name`: full name.
   - `Person`: the People row. `Week`: the Weeks row for the meeting date.
   - `Meeting date`, `Prepared` (today), `Reviewed: __NO__`.
   - `The one thing`: copied from the brief.
6. **In chat:** the one thing, then the two or three questions, then the link.

## Brief template

```markdown
# 1:1 · <Full Name> · <meeting day and time>
Prepared YYYY-MM-DD · Last 1:1: <date, or "first session">

**The one thing:** <one or two sentences about the person, not a deliverable: an obstacle
they named, a frustration, a growth step, a signal of load>

## Last time
What they raised as good, not good, or in the way, from the prior brief's Outcome. For each
obstacle: did it move, and who moved it?

## What I owe them
Plain English, linked IDs. Mark anything closed since last time.

## From their status page
Only items flagged for discussion and decisions they need from me. If none: "Nothing flagged.
Leave the time to them."

## Growth thread
The running topic and this meeting's slot. Say if a slot is overdue.

## Questions to ask
Two or three open questions drawn from the above. Their agenda comes first.

## Signals
PTO, wins worth recognizing, private items named without detail.

## Proposed ledger updates
Closures with evidence and new asks I took on. Applied only when I confirm.
```

Keep it to one screen. The brief serves the conversation. The ledger is the record.

## Self-check

- "The one thing" is about the person, not a deliverable
- Nothing they owe the owner, no progress reporting, only status-page flags and decisions
- No third-party messages, no transcript content, no private detail
- Growth slot named, with any overdue slot called out
- Saved once, linked to its person and week
