# Chief of Staff

A private chief of staff for leaders, built on Claude Code and Notion.

The work runs on a rhythm: plan the week, plan each day, prep each 1:1, review the week, and
keep track of every ask and promise along the way. This plugin does the assembly. It reads
your calendar, your sent mail and your Slack, and writes plans, reviews and 1:1 briefs into a
private Notion workspace, where each one reads the ones before it.

It never sends, posts, schedules or shares anything. When a message or a calendar hold would
help, it says so and leaves the action to you.

## The six skills

| Skill | Your question | Writes to |
|---|---|---|
| `setup` | Get me started | Creates the Notion workspace and the config |
| `commitments-ledger` | What did I promise, and what am I owed? | Commitments |
| `1on1-prep` | What does this person need from our time? | 1:1 Briefs |
| `daily-plan` | What matters today? | Plans & Reviews |
| `weekly-plan` | What is this week for? | Plans & Reviews |
| `weekly-review` | What actually happened? | Plans & Reviews, Weeks |

## How they fit together

```text
   calendar · sent mail · Slack            (read only)
                  │
                  ▼
   ┌──────── commitments-ledger ────────┐
   │   the spine: asks and promises     │
   └──┬─────────────┬────────────────┬──┘
      ▼             ▼                ▼
  weekly-plan ──▶ daily-plan     1on1-prep
      ▲             │                │
      │             ▼                ▼
      └──────── weekly-review ◀──────┘
                    │
                    └──▶ proposed ledger closures (you confirm)
```

A typical week: the ledger and the weekly plan on Monday morning, a daily plan each morning,
1:1 prep before each 1:1, and the review and the ledger again on Friday afternoon.

## What you need

- **Claude Code**, with this plugin installed.
- **Notion,** connected in Claude Code (`/mcp`). Required.
- **Optional sources,** each of which the skills skip cleanly when absent:

| Source | Options | Tested |
|---|---|---|
| Calendar | Microsoft 365, Notion Calendar, Google Calendar | Microsoft 365 and Notion Calendar |
| Mail | Microsoft 365, Gmail | Microsoft 365 |
| Chat | Slack | Slack |

Google Calendar and Gmail should work through any connector that can search them, but have not
been tested. The skills say so in their output when you use them.

## Install

```bash
claude plugin marketplace add enalbenerraw/blanewarrene
claude plugin install chief-of-staff@blanewarrene-marketplace
```

Then run `/reload-plugins`, and:

```text
/chief-of-staff:setup
```

Setup asks a few questions, creates a private Chief of Staff page with five databases, and
writes `~/.config/chief-of-staff/config.json`. Then build your ledger:

```text
/chief-of-staff:commitments-ledger
```

## Your data

- Everything the plugin writes goes to the private Notion page setup created. Nothing is
  shared, and nothing goes into a repo or a local file except the config.
- The config holds your Notion database IDs, your timezone, and optionally your email and
  Slack member ID. It never leaves your machine.
- The plugin reads your own sent messages, your threads with the person you are prepping for,
  and explicit asks sent to you by your direct reports, peers and manager. It does not trawl
  channels or read other people's conversations.
- Mark a commitment **Private** (personnel, compensation, health, legal) and its detail stays
  on that row. Everywhere else it appears only as a short label and a link. In 1:1 briefs,
  which are often open during the meeting, it shows only as "a private item".

## Why it works this way

- **Your own outbound text is the source of truth.** What you wrote is what you committed to.
  The one inbound exception is an explicit ask of you from someone you work with closely,
  because a scan of only your own messages misses those.
- **The ledger only moves forward.** A scan adds items, closes them on evidence, and appends
  notes. It never reopens what you closed, changes a due date you set, or overwrites a row you
  edited. You can work the ledger by hand without the next scan undoing you.
- **Closures need evidence.** Without it, an item goes to Possibly done with a note saying what
  would confirm it.
- **The plugin never reads its own output.** Plans and reviews summarize the ledger. Scanning
  them would count every item twice.
- **A 1:1 is about the person, not their task list.** The brief covers what you owe them, what
  they flagged, what came up last time and the growth conversation that is due. Status belongs
  on their own status page. If you want to know what someone owes you, ask the ledger.
- **Never invent.** A missing name, number or date becomes a `TODO` that says what is missing.

## Not in this version

- **Scheduled runs.** Every skill runs when you ask. A scheduler for unattended morning and
  Friday runs, with connector health checks and a digest to your own Slack DM, is planned.
- **Google Workspace testing.** See above.

## License

MIT. See [LICENSE](LICENSE).

---

*Created by Blane Warrene, blanewarrene.com*
