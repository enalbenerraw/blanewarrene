---
name: daily-plan
description: Write today's plan in one screen. Reads today's calendar, this week's plan, yesterday's carry-over, the 1:1 briefs for today, and what is due in the commitments ledger, then names the top priority and the biggest risk. Saves to the Notion Plans & Reviews database.
when_to_use: Trigger on "/chief-of-staff:daily-plan", "plan my day", "what matters today", "daily plan", or "what's on today".
---

# Daily Plan

A plan read before the first meeting. The top of the page answers what matters today and what
is at risk in under fifteen lines.

Read `../../references/conventions.md` and load the config as `../../references/config.md`
describes. Query patterns are in `../../references/sources.md`.

## Steps

1. **Date.** Today in the owner's timezone, unless they name another day.
2. **Read, in parallel:**
   - **Calendar** for the day: every event, out-of-office, travel.
   - **This week's plan:** the Plans & Reviews page `YYYY-Www · Weekly plan`. If there is none,
     say so and plan from the calendar and the ledger.
   - **The previous working day's plan,** `YYYY-MM-DD · Daily plan`, for carry-over.
   - **1:1 Briefs** whose `Meeting date` is today. Match each to its meeting by person.
   - **Commitments,** Status not Done or Dropped: I owe with `Due` on or before the next working
     day, or already overdue; Owed to me with `Due` today or overdue.
3. **Decide the top priority:** the one thing that, done today, moves this week's plan most. If
   the calendar leaves no room for it, that is the risk.
4. **Write the plan** (template below). If today's page exists, update it.
5. **Save** to Plans & Reviews: `Name` `YYYY-MM-DD · Daily plan`, `Type: Daily plan`, `Date`
   today, `Week`, `Source: Interactive`, `Reviewed: __NO__`, and `Top priority` and `At risk`
   copied from their lines.
6. **In chat:** the top priority, the meeting count, the link.

## Template

```markdown
# Daily plan · <Weekday YYYY-MM-DD>

**Top priority:** <one line>
**At risk:** <one line, or "Nothing flagged">

## Meetings
| Time | Meeting | Prep |
|---|---|---|
| 09:00 | 1:1 with Priya Shah | [brief](url), or "no brief: run 1:1 prep" |

## Due
Commitments due today or overdue, plain English with linked IDs. I owe first.

## From this week's plan
Which of the week's priorities today advances, and how.

## Carried over
What yesterday's plan left open, and whether it still matters.

## Recommended focus time
Open windows of 45 minutes or more, and what to use each for. These are suggestions for me to
book, not holds that were made.

## Assumptions
Anything inferred, unreachable or `TODO`.
```

Drop any section with nothing in it, except Meetings and Due.

## Self-check

- Top priority and At risk are on their own lines near the top
- Every 1:1 shows a brief link or says "no brief"
- Every commitment is plain English with its linked ID
- No calendar event was created or changed
