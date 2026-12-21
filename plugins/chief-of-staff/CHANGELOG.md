# Changelog

All notable changes to this plugin are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-21

### Added

- `setup`: creates a private Chief of Staff page in Notion with five databases (Commitments,
  People, Weeks, Plans & Reviews, 1:1 Briefs), checks the calendar, mail and chat connectors,
  and writes `~/.config/chief-of-staff/config.json`.
- `commitments-ledger`: scans the owner's sent mail and Slack, plus explicit asks from direct
  reports, peers and manager, into the Commitments database. Forward-only, evidence-based
  closures, private items kept on their rows. Also answers ledger queries and direct updates.
- `1on1-prep`: a person-first brief per 1:1, with what the owner owes, status-page flags, the
  prior brief's outcome and a growth rotation.
- `daily-plan`, `weekly-plan`, `weekly-review`: plans and reviews that read each other and the
  ledger, saved to Plans & Reviews.
- Shared references: config, conventions, sources, and the Notion schema.
- Interactive use only. Scheduled runs are planned for a later version.
