---
name: weekly-plan
description: Plan the week. Reads last week's review and plan, the commitments ledger, this week's calendar and meeting load, and the 1:1s ahead, then sets three priorities, the top one, and the biggest risk, with one diagram of the week's load. Saves to the Notion Plans & Reviews database.
when_to_use: Trigger on "/chief-of-staff:weekly-plan", "plan my week", "weekly plan", "what should this week be about", or "set next week's priorities".
---

# Weekly Plan

Three priorities, honestly sized against the calendar, with last week's carry-over dealt with
explicitly.

Read `../../references/conventions.md` and load the config as `../../references/config.md`
describes. Query patterns are in `../../references/sources.md`.

## Which week

Monday through Thursday: this week (plan the days that remain). Friday after noon through
Sunday: next week. If the owner names a week, use it.

## Steps

1. **Read, in parallel:**
   - **Last week's review,** `YYYY-Www · Weekly review`, and **last week's plan.** If there is no
     review, say so.
   - **Commitments,** Status not Done or Dropped: everything I owe, and Owed to me items due
     this week or overdue.
   - **Calendar** for the week: events per day, out-of-office, travel, and the 1:1s.
   - **People** marked Active, to spot anyone with no 1:1 on the calendar in the last month.
2. **Meeting load:** hours per day and for the week (see `sources.md`). A day above six hours
   of meetings has no room for priority work.
3. **Carry-over:** for each item last week's review carried forward, decide: keep it as a
   priority, fold it into one, or drop it with a reason. Say which.
4. **Choose three priorities.** For each: why it matters this week, and what done looks like by
   Friday. Mark the top one. Fewer than three is fine; more is not.
5. **Write the plan** (template below) and **save** to Plans & Reviews: `Name`
   `YYYY-Www · Weekly plan`, `Type: Weekly plan`, `Date` the Monday, `Week`,
   `Source: Interactive`, `Reviewed: __NO__`, and `Top priority` and `At risk` from their lines.
6. **In chat:** the three priorities, the meeting load in hours, the link.

## Template

```markdown
# Weekly plan · YYYY-Www (<Mon date> to <Fri date>)

**Top priority:** <one line>
**At risk:** <one line>

## Priorities
1. **<Priority>.** Why now: ... Done by Friday means: ...
2. ...
3. ...

## Load
<one ASCII chart: meeting hours per day against a six-hour line>

## Carried over from last week
Each item and the decision: kept, folded in, or dropped (with the reason).

## Commitments this week
I owe, then owed to me. Plain English with linked IDs.

## 1:1s
Who and when. Anyone Active with no 1:1 in a month.

## Calendar recommendations
Holds to book, meetings to decline or shorten. For me to act on.

## Assumptions
Anything inferred, unreachable or `TODO`.
```

One diagram only.

## Self-check

- No more than three priorities, each with a "done by Friday"
- Every carry-over item has a decision
- Load is computed from the calendar, not estimated
- Recommendations are written as recommendations. No event was created or changed
