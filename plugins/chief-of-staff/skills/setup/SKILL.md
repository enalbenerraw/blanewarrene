---
name: setup
description: Set up the Chief of Staff workspace. Creates a private Notion page with five databases (Commitments, People, Weeks, Plans & Reviews, 1:1 Briefs), checks which calendar, mail and chat connectors are available, and writes the config every other skill in this plugin reads. Run once, or again to repair a broken config.
when_to_use: Trigger on "/chief-of-staff:setup", "set up my chief of staff", "install the chief of staff workspace", "my chief of staff config is broken", or when another skill in this plugin reports that the config is missing.
---

# Setup

Build the owner's private Chief of Staff workspace in Notion and write
`~/.config/chief-of-staff/config.json`. Read `../../references/conventions.md` first, then
`../../references/config.md`, `../../references/sources.md` and `../../references/notion-schema.md`.

## 1. Check for an existing config

If `~/.config/chief-of-staff/config.json` exists, fetch each data source in it.

- All five resolve: say the workspace is already set up, list what is configured, and ask what
  they want to change. Do not create anything new.
- Some fail: name them and offer to recreate only those, then update the config.

## 2. Ask, in one round

Use AskUserQuestion where the choices are fixed, plain questions otherwise:

1. Your name, as colleagues write it.
2. Your timezone (offer the system's, from `date +%Z` and the IANA name if you can find it).
3. Your work email (optional; it tells internal 1:1s from external meetings).
4. Calendar source: Microsoft 365, Notion Calendar, Google Calendar (untested), or none.
5. Mail source: Microsoft 365, Gmail (untested), or none.
6. Chat source: Slack or none.
7. Where the Chief of Staff page should live: a Notion page URL to put it under, or private at
   the top level of the workspace (recommended).

## 3. Check the connectors

- **Notion is required.** If no Notion tools are available, stop and tell the owner to connect
  Notion (in Claude Code, `/mcp`) and run setup again.
- For each chosen source, find its tools as `sources.md` describes. If one is missing, tell the
  owner, set that source to `none`, and continue. They can rerun setup after connecting it.
- With Slack, find the owner's member ID: read their own profile with the Slack profile tool,
  or search users by their name and confirm the match with them. Never guess an ID.

## 4. Create the workspace

1. Create the page `Chief of Staff` at the chosen location, private. Content: one short
   paragraph saying what lives here and that the plugin writes only to these databases.
2. Create the databases under it, in the order and with the statements in `notion-schema.md`:
   Weeks, People, then Plans & Reviews, Commitments, 1:1 Briefs. Capture each data source ID
   from the tool's result before the next call needs it.
3. Fetch each data source and confirm every property in the schema exists with the right type.
   If one is missing, add it with the connector's update tool and say so.
4. Create the current week's Weeks row.

## 5. Seed People (optional)

Ask: "Who do you meet with one-on-one? Give a name and relationship for each (direct report,
peer, manager, skip level). Email and Slack ID are optional." Create a People row for each with
`Active` checked and only the fields they gave. Skip this if they would rather add people later.

## 6. Write the config

Write `~/.config/chief-of-staff/config.json` in the shape `config.md` shows, with
`ledger.scanned_through` as `null` and `ledger.first_scan_days` as 14. Create the folder if
needed. Show the owner the file path, not its contents.

## 7. Report

In chat, in this order:

1. The Chief of Staff page link.
2. Sources: which are connected and which are `none`.
3. The suggested Commitments views from `notion-schema.md`, for them to add in Notion.
4. Next step: "Run `/chief-of-staff:commitments-ledger` to build your ledger from the last two
   weeks of your sent messages. Then `/chief-of-staff:weekly-plan`."

## Self-check

- Nothing was created outside the Chief of Staff page, and nothing was shared
- All five data sources fetched cleanly and match the schema
- The config has no `TODO` in a required field, and no guessed Slack ID
- Any untested source is named as untested in the report
