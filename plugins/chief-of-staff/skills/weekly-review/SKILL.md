---
name: weekly-review
description: Review the week against its plan. Reads the weekly plan, each daily plan, the 1:1 briefs and their outcomes, the calendar and the commitments ledger, then says what moved, what slipped and why, and the one thing carrying into next week. Proposes ledger closures with evidence. Saves to the Notion Plans & Reviews database and sets the week's headline.
when_to_use: Trigger on "/chief-of-staff:weekly-review", "review my week", "weekly review", "how did this week go", or "what slipped this week".
---

# Weekly Review

An honest comparison of what the week was meant to do and what it did, written so next week's
plan can act on it.

Read `../../references/conventions.md` and load the config as `../../references/config.md`
describes. Query patterns are in `../../references/sources.md`.

## Which week

Friday through Sunday: the week ending. Monday through Thursday: ask whether they mean last
week (the default) or the week so far.

## Steps

1. **Read, in parallel:**
   - **This week's plan** and **each daily plan** in Plans & Reviews. If there is no weekly plan,
     say so plainly, review against the calendar instead, and note it as a process gap.
   - **1:1 Briefs** with a `Meeting date` this week, with their `Outcome`.
   - **Commitments:** rows closed this week, opened this week, and open and overdue.
   - **Calendar** for the week: actual meeting hours against what the plan expected.
   - **Sent mail and chat** for the week, only to find evidence that a priority or a commitment
     moved.
2. **Score each priority:** Done, Partial or Slipped, with the evidence. For anything not Done,
   say why, and mark whether the reason is known or `(inferred)`.
3. **Find closures:** open commitments with evidence in the week that they happened. Do not
   update them. List them under "For the ledger" with the evidence.
4. **Write the review** (template below) and **save** to Plans & Reviews: `Name`
   `YYYY-Www · Weekly review`, `Type: Weekly review`, `Date` the Friday, `Week`,
   `Source: Interactive`, `Reviewed: __NO__`, `Top priority` set to the headline, `At risk` to
   the biggest slip. Set the Weeks row's `Headline` too.
5. **In chat:** the headline, what shipped, what slipped, the one thing carrying forward, and
   the link. Then offer to apply the "For the ledger" closures. Apply only the ones the owner
   confirms, with `Last touched by: Me`.

## Template

```markdown
# Weekly review · YYYY-Www

**Headline:** <one line: what this week was, honestly>
**At risk:** <the biggest slip, one line>

## Plan against actual
| Priority | Result | Evidence |
|---|---|---|
| ... | Done, Partial or Slipped | ... |

## What moved
Commitments closed this week and other wins, linked IDs.

## What slipped, and why
Known causes first, then inferred ones, marked.

## From the 1:1s
Follow-ups the outcomes created. Private items by linked ID only.

## Time
Meeting hours against plan. Where the week went that the plan did not expect.

## Carry into next week
The one thing, then anything else worth keeping.

## For the ledger
Proposed closures, each with its linked ID and the evidence. Not applied until I confirm.

## Assumptions
Anything inferred, unreachable or `TODO`.
```

## Self-check

- Every priority from the plan is scored, with evidence
- Known and inferred causes are separated
- No ledger row changed without the owner's confirmation in the session
- The week's headline is set on the Weeks row
