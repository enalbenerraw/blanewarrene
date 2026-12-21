# Notion schema

Five databases under one private page. `setup` creates them in this order, because the later
three relate to the first two. Each statement is for the Notion connector's create-database
tool. Replace `<WEEKS_DS>` and `<PEOPLE_DS>` with the data source IDs the first two calls
return (the ID only, without `collection://`).

```text
                 ┌──────────────── Chief of Staff (private page) ───────────────┐
                 │                                                              │
   People ◀──────┼── Commitments ──────▶ Weeks ◀────── Plans & Reviews          │
     ▲           │                         ▲                                    │
     └───────────┼── 1:1 Briefs ───────────┘                                    │
                 └──────────────────────────────────────────────────────────────┘
```

## 1. Weeks

The hub every other page links to, one row per ISO week.

```sql
CREATE TABLE ("Name" TITLE, "Week of" DATE, "Headline" RICH_TEXT)
```

`Name` is `YYYY-Www`. `Week of` spans Monday to Sunday. `Headline` comes from that week's review.

## 2. People

```sql
CREATE TABLE ("Name" TITLE, "Active" CHECKBOX,
  "Relationship" SELECT('Direct report':blue, 'Peer':green, 'Manager':purple, 'Skip level':gray, 'External':orange, 'Other':default),
  "Email" EMAIL, "Slack ID" RICH_TEXT, "ID prefix" RICH_TEXT, "Status page" URL, "Notes" RICH_TEXT)
```

The owner fills these in. Skills create a row with `Name` and `Active` only, and never write the
other fields. `ID prefix` overrides the initials used for commitment IDs. `Status page` is an
optional link to wherever this person keeps their own status (a Slack canvas, a Notion page, a
doc). The 1:1 brief reads it.

## 3. Plans & Reviews

```sql
CREATE TABLE ("Name" TITLE,
  "Type" SELECT('Daily plan':blue, 'Weekly plan':green, 'Weekly review':purple),
  "Date" DATE, "Week" RELATION('<WEEKS_DS>'),
  "Top priority" RICH_TEXT, "At risk" RICH_TEXT,
  "Source" SELECT('Interactive':default, 'Scheduled':gray), "Reviewed" CHECKBOX)
```

| Type | `Name` | `Date` |
|---|---|---|
| Daily plan | `YYYY-MM-DD · Daily plan` | That day |
| Weekly plan | `YYYY-Www · Weekly plan` | Monday of that week |
| Weekly review | `YYYY-Www · Weekly review` | Friday of that week |

`Top priority` holds a review's headline. `Source` is `Interactive` in this version.

## 4. Commitments

The ledger itself. The owner works it directly, and every scan builds on what they left.

```sql
CREATE TABLE ("Item" TITLE, "ID" RICH_TEXT,
  "Direction" SELECT('I owe':blue, 'Owed to me':green, 'Joint':purple),
  "Status" SELECT('Open':default, 'In progress':blue, 'Possibly done':yellow, 'Done':green, 'Dropped':gray),
  "Status note" RICH_TEXT, "Person" RELATION('<PEOPLE_DS>'), "Person name" RICH_TEXT,
  "Opened" DATE, "Due" DATE, "Due note" RICH_TEXT, "Closed" DATE,
  "Source" RICH_TEXT, "Evidence" RICH_TEXT, "Private" CHECKBOX,
  "Week opened" RELATION('<WEEKS_DS>'), "Last touched by" SELECT('Scan':gray, 'Me':blue))
```

Suggested views for the owner to add: Open and I owe, Owed to me, Possibly done (to confirm),
Overdue, By person, Private.

## 5. 1:1 Briefs

```sql
CREATE TABLE ("Name" TITLE, "Person" RELATION('<PEOPLE_DS>'), "Person name" RICH_TEXT,
  "Meeting date" DATE, "Prepared" DATE, "Week" RELATION('<WEEKS_DS>'),
  "The one thing" RICH_TEXT, "Outcome" RICH_TEXT, "Reviewed" CHECKBOX)
```

`Name` is `YYYY-MM-DD · Full Name` (the meeting date). `Outcome` is the owner's: a line or two
after the meeting on what came up. The next brief for that person reads it.
