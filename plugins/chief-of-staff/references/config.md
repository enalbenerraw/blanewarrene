# Config

Every skill in this plugin reads one file before it does anything else:

```text
~/.config/chief-of-staff/config.json
```

The `setup` skill writes it. The other skills read it, and only `commitments-ledger` writes to
it afterward (it advances `ledger.scanned_through`).

## Load it

1. Read the file.
2. If it is missing, stop and tell the user: "Run `/chief-of-staff:setup` first. It creates your
   Notion workspace and this config."
3. If a required field below is empty or still says `TODO`, stop and name the field.
4. Never print the whole file back to the user unless they ask. It holds their IDs.

## Shape

```json
{
  "version": 1,
  "owner": {
    "name": "Dana Kim",
    "timezone": "America/New_York",
    "email": "dana@example.com",
    "slack_user_id": "U00000000"
  },
  "notion": {
    "home_page": "https://www.notion.so/...",
    "commitments": "collection://...",
    "people": "collection://...",
    "weeks": "collection://...",
    "plans": "collection://...",
    "briefs": "collection://..."
  },
  "sources": {
    "calendar": "microsoft-365",
    "mail": "microsoft-365",
    "chat": "slack"
  },
  "ledger": {
    "scanned_through": null,
    "first_scan_days": 14
  }
}
```

| Field | Required | Meaning |
|---|---|---|
| `owner.name` | Yes | The person this chief of staff works for. Written as "you" in every output |
| `owner.timezone` | Yes | IANA name. Every date and time is computed and shown in it |
| `owner.email` | No | Used to tell internal 1:1s from external meetings (same email domain) |
| `owner.slack_user_id` | If `chat` is `slack` | The owner's Slack member ID, for `from:` and `to:` searches |
| `notion.*` | Yes | The home page URL and the five data sources `setup` created |
| `sources.calendar` | Yes | `microsoft-365`, `notion-calendar`, `google-calendar` or `none` |
| `sources.mail` | Yes | `microsoft-365`, `gmail` or `none` |
| `sources.chat` | Yes | `slack` or `none` |
| `ledger.scanned_through` | No | `YYYY-MM-DDTHH:MM` in the owner's timezone. `null` until the first scan |
| `ledger.first_scan_days` | No | How far back the first scan looks. Default 14 |

See `sources.md` for what each source value means and which are tested.
