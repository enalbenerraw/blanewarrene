# Sources

The skills need three capabilities beyond Notion. Each is optional: with `none`, a skill skips
that source and says so in its output.

| Capability | Used for |
|---|---|
| Calendar | Today's and this week's meetings, 1:1s, out-of-office, meeting load |
| Mail | What the owner sent (commitments), threads with one person (1:1 prep) |
| Chat | What the owner wrote (commitments), DMs with one person, asks sent to the owner |

## Find the tools

Tool names depend on how a connector was installed (a claude.ai connector, a local MCP server,
a plugin). Find them by keyword with ToolSearch, then load their schemas before calling them.

| Config value | Search for | Tested |
|---|---|---|
| `microsoft-365` (calendar and mail) | `outlook calendar`, `outlook email` | Yes, with the claude.ai Microsoft 365 connector |
| `notion-calendar` | `notion calendar list events` | Yes, with the Notion connector |
| `slack` | `slack search` | Yes, with the claude.ai Slack connector |
| `google-calendar`, `gmail` | `google calendar`, `gmail` | **No.** Use the equivalent search and add "source untested" under Assumptions |

If the configured tool is not available in this session, say which one, skip it, and continue.

## Query patterns

All windows are in the owner's timezone.

**Calendar**
- A day or a week of events: search with the start and end of the window. Skip cancelled and
  declined events. Keep all-day events only for out-of-office and travel signals.
- **A 1:1** is an event with exactly two attendees: the owner and one other person. If
  `owner.email` is set and the other person's email domain differs, treat it as external and
  skip it unless that person is in People with a relationship other than External.
- Meeting load: sum the hours of accepted or tentative events, excluding all-day events.

**Mail**
- Sent mail in a window: the Sent Items folder (Microsoft 365) or `in:sent after:` (Gmail),
  newest first, paging until the window is covered. Skip calendar accepts and auto-replies.
- One person: messages from their address, plus sent messages to them.
- Subjects and first lines usually suffice. Read a full message only when an ask is unclear.

**Slack** (with `owner.slack_user_id` as `ME`)
- What the owner wrote: `from:<@ME> after:YYYY-MM-DD`, sorted by timestamp, paging by cursor.
- A DM with one person: `in:<@THEIR_ID>` when People has their `Slack ID`; otherwise search by
  name and say so.
- Asks sent to the owner: `to:<@ME> after:YYYY-MM-DD`, limited to people in People with a
  relationship of Direct report, Peer or Manager.
- Do not trawl channels. Read a channel thread only when the owner is in it and it bears on a
  specific item.

## Read only

Even when a connector offers write tools (send, create event, accept, post), do not call them.
See `conventions.md`, rule 2.
