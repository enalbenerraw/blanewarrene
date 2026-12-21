---
name: commitments-ledger
description: Keep a private ledger of what you asked of whom and what you promised, extracted from your own sent mail and Slack messages into a Notion Commitments database. Scans forward from the last scan, closes items only on evidence, and never overwrites your edits. Also answers "what do I owe" and "what does <person> owe me", and applies direct updates like "mark PS-4 done".
when_to_use: Trigger on "/chief-of-staff:commitments-ledger", "update the ledger", "run the commitments scan", "what do I owe", "what do I owe <person>", "what does <person> owe me", "mark <ID> done", "drop <ID>", or "what's overdue".
---

# Commitments Ledger

Commitments outgrow memory fast: each 1:1 produces asks in both directions. This skill extracts
them from what the owner actually wrote, into the Commitments database, which is the ledger
itself. The owner edits it freely (status, due dates, notes), and each scan builds on what they
left. The plans, reviews and 1:1 briefs all read from it.

Read `../../references/conventions.md` and load the config as `../../references/config.md`
describes. Query patterns are in `../../references/sources.md`.

## Three modes

| The owner says | Do |
|---|---|
| "what do I owe", "what does Priya owe me", "what's overdue" | Query only. Status not Done or Dropped, filtered by `Direction` and `Person name`, or `Due` before today. No scan |
| "mark PS-4 done", "drop PS-4", "PS-4 is due Friday" | Direct update. Done gets `Closed` today and `Evidence: confirmed by owner`. Set `Last touched by: Me` |
| "update the ledger", "run the scan" | The scan below |

Answer queries in plain sentences, each item in plain English with its linked ID.

## Hard rules for a scan

1. **The owner's own outbound text is the spine.** Read messages they wrote: sent mail and Slack
   `from:` them. Read a reply in a thread only to decide whether an item closed, and never quote
   it beyond "reply indicates done".
2. **One narrow inbound pass.** Read Slack DMs sent to the owner by People whose relationship is
   Direct report, Peer or Manager, and extract only an explicit ask of the owner. Not FYIs,
   status or discussion. Put `(inbound)` in the Status note and the sender and date in Source.
3. **Skip this plugin's own output.** Plans, reviews and briefs in the Chief of Staff databases
   are never a source.
4. **Extract, never infer silently.** An item enters only when the text contains the ask or the
   promise. If it is implied, put `(inferred)` in the Status note. Set `Due` only when the
   message states a date.
5. **Agenda messages give up their stated asks, not their topics.** In "for our 1:1..." a bullet
   that asks or promises something becomes an item. One that names a topic does not.
6. **Private items keep their detail on the row.** An item touching personnel judgment,
   compensation, health or legal matters gets an ID with a `P` (`PS-P2`) and `Private` checked.
   `Item` is a short label (person and topic). The row's page content holds the detail under
   `## Detail` and links to each message under `## Sources`. A later scan appends dated entries
   under `## Detail` rather than rewriting it.
7. **Closures need evidence.** Move to Done only with evidence in `Evidence` and a `Closed`
   date. Otherwise set Possibly done and say in the Status note what would confirm it.
8. **The owner's edits win. A scan only moves forward.** A scan may add rows; move Open or In
   progress to Possibly done or Done; append to the Status note with a date prefix; and fill an
   empty `Due` when a message states one. It never reopens Done or Dropped, never changes a
   `Due` already set, never rewrites `Item`, and never touches a row whose `Last touched by` is
   Me except to append to its Status note. Every row a scan writes gets `Last touched by: Scan`.

## A scan, step by step

1. **Window.** Start at `ledger.scanned_through`, or `first_scan_days` ago on the first run.
   End now.
2. **Current state.** Query Commitments for rows with Status not Done or Dropped (for matching
   and closures), and for every `ID` (so new IDs continue each prefix without reuse).
3. **Pull sources in parallel:** sent mail and Slack `from:` the owner across the window, then
   the inbound pass. A source set to `none` is skipped and named in the report.
4. **Match before you add.** For each candidate, look for a live row with the same person and
   the same ask. Update it rather than duplicate it.
5. **New rows:**
   - `ID`: the person's `ID prefix` from People, else their initials. If those initials already
     belong to someone else, add a letter. Then the next number for that prefix.
   - `Direction`: I owe, Owed to me, or Joint. `Status: Open`. `Opened`: the message date.
   - `Person`: the People row (create with `Name` and `Active` only if missing).
     `Person name`: their full name.
   - `Source`: a link or exact pointer to the message. `Week opened`: the Weeks row.
6. **Closures:** for each live row, look in the window for evidence it happened (the
   deliverable sent, a reply saying done). Apply rule 7.
7. **Advance the window** only after every write has landed: set `ledger.scanned_through` in
   the config to the end of the window, editing only that field.
8. **Report** in plain sentences, no tables: new items, closures with their evidence, items
   moved to Possibly done and what would confirm each, and anything open more than two weeks
   with no movement. Private items as `a private item ([ID](url))`.

## Self-check

- Every new row traces to a message the owner wrote, or an explicit inbound ask marked as one
- No invented due dates. Every Done has Evidence and a Closed date
- No Done or Dropped row reopened, no set Due changed, no row the owner touched overwritten
- Private detail sits only on its row
- The window advanced only after the writes landed
