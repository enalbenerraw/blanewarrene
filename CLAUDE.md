# Project: Product in Acquisitions OS

A Claude plugin packaging the 90-Day Product Integration Framework as a working operating system for product leaders running post-acquisition integrations. Distributed via the `enalbenerraw/blanewarrene` repo, premium tier of the Substack newsletter, and (eventually) a Teachable course.

## Where this lives in the repo

```
plugins/
└── product-in-acquisitions-os/
    ├── .claude-plugin/
    │   └── plugin.json              # Plugin manifest
    ├── skills/
    │   ├── week-0-readiness/        # Pre-close prep
    │   ├── roadmap-convergence/     # Weeks 1 to 8
    │   ├── positioning-stability/   # Sales enablement and outreach
    │   └── people-integration/      # Acquired team belonging and retention
    └── README.md
```

The marketplace manifest at the repo root makes the plugin installable by any Claude Code or Cowork user via the `claude plugin install` command.

## Author conventions (apply to ALL plugin content)

- **No em dashes.** Use commas, parentheses, or sentence breaks instead. This is a non-negotiable style rule.
- **CxO-appropriate tone.** Direct, evidence-led, never sycophantic. The audience is VP of Product, Head of Product, CPO at acquiring companies. Speak peer to peer.
- **Attribution footer on every generated deliverable.** Each skill must end produced markdown with: `Created by Blane Warrene, blanewarrene.com`. One string across every plugin, with no per-plugin variant, so it cannot drift. blanewarrene.com is the canonical home; Substack syndicates and is linked from the root README, not from deliverables. **Exception: `chief-of-staff`.** Its output is the user's own private working pages (plans, reviews, briefs, ledger rows), so its skills add no footer. Its README and release notes still carry it.
- **Reference templates over generation.** Each SKILL.md uses progressive disclosure: lean instructions in the body, detailed templates in `references/`. Do not regenerate templates Claude already has on disk.
- **Imperative voice in SKILL.md bodies.** Write skill bodies as instructions FOR Claude (verb-first directives), not user-facing documentation.

## What is in each skill

Each skill produces 4 to 6 named deliverables. Do not invent new deliverables; the framework is intentionally bounded.

### week-0-readiness
1. Product Integration Owner charter
2. Decision rights one-pager
3. Combined product narrative (one page)
4. Customer commitment inventory (template + starter rows)
5. Five-question Day 1 readiness check (gating)

### roadmap-convergence
1. Roadmap map (both products, themes, dependencies)
2. Conflict log (categorized by Vision, Sequencing, Scope)
3. Three session facilitation guides (Readout, Conflict Diagnosis, Decision Session)
4. Merged roadmap (90 days plus 12-month horizon)
5. 30/60/90 execution plan with measurable outcomes

### positioning-stability
1. Positioning statement (one paragraph, customer outcome framed)
2. Sales FAQ (15 questions reps will get in the first 60 days)
3. Talk track (90-second version of the story)
4. Competitive response scripts (5 most likely competitor plays)
5. Top-20 outreach plan
6. Advisory council charter (lightweight, first 90 days)

### people-integration
1. Decision map session template (run in weeks 1 to 2)
2. Mentor pairing matrix (paired by function, not seniority)
3. 30/60/90 ownership plan (real scope, real influence)
4. Retention risk review (purpose and influence, not compensation)
5. 1:1 coaching question library

## Versioning and release process

Each plugin versions and ships independently using a plugin-specific tag prefix. The repo uses semver in each plugin's `plugin.json`.

| Artifact | Tag pattern | Workflow |
|---|---|---|
| `product-in-acquisitions-os` | `pia-v<version>` | `.github/workflows/release-pia.yml` |
| `job-interview-meeting-preparation` | `interview-v<version>` | `.github/workflows/release-interview.yml` |
| `comparative-landscape-brief` | `clb-v<version>` | `.github/workflows/release-clb.yml` |
| `ai-adoption-os` | `adopt-v<version>` | `.github/workflows/release-adopt.yml` |
| `four-agent-fleet` | `fleet-v<version>` | `.github/workflows/release-fleet.yml` |
| `chief-of-staff` | `cos-v<version>` | `.github/workflows/release-cos.yml` |
| `meeting-prep-capture` (Chrome extension) | `meeting-prep-v<version>` | `.github/workflows/release-meeting-prep.yml` |

The release workflows trigger on the short prefix tags above (`pia-v*`, `interview-v*`, `clb-v*`, `adopt-v*`, `fleet-v*`, `cos-v*`, `meeting-prep-v*`). That short prefix is the convention; the tag you push must use it or no workflow fires.

The `meeting-prep-capture` extension is not a marketplace plugin. Its workflow validates the manifest (must be Manifest V3), enforces that the tag matches `manifest.json` `version`, then zips the loadable extension (manifest at the zip root, docs excluded) and attaches it to a GitHub release for upload to the Chrome Web Store. There is no `marketplace.json` entry to sync for it.

Note that `claude plugin tag` emits a different tag name, `<plugin-name>--v<version>` (e.g. `product-in-acquisitions-os--v0.3.0`), which does NOT match the workflow triggers. Do not push its tag to release. Use it only as a pre-flight validator, because it checks that the plugin's `plugin.json` and the marketplace entry in `.claude-plugin/marketplace.json` agree on version. This prevents the "phantom release" bug where a tag ships v0.2.0 but the marketplace resolver still installs v0.1.0:

```bash
# From repo root, with both manifests bumped to the new version.
# 1. Validate the two manifests agree (does not create the release tag):
claude plugin tag --dry-run plugins/product-in-acquisitions-os

# 2. Create and push the short-prefix tag the workflow actually listens on:
git tag -a pia-v<version> -m "product-in-acquisitions-os <version>"
git push origin pia-v<version>
```

All four plugin release workflows also auto-sync `marketplace.json` on `main` after the tag fires, so a slip is recoverable, but it is much cleaner to catch a version mismatch with the dry run before pushing the tag.

Each workflow triggers only on its prefix, packages just its own plugin into a `.plugin` file (which is a zip with a custom extension), and attaches it to a plugin-specific GitHub release. Subscribers download the latest from the stable Releases URL.

When adding another plugin in the future, follow the same pattern: pick a short tag prefix (e.g. `<short-name>-v*`), add a dedicated `release-<short-name>.yml` workflow, and the existing workflows are unaffected.

## Marketplace install

The repo root contains `.claude-plugin/marketplace.json` which lists the plugins. Users add the marketplace once, then install per plugin:

```bash
claude plugin marketplace add enalbenerraw/blanewarrene
claude plugin install <plugin-name>@blanewarrene-marketplace
```

`claude plugin install` takes a **plugin name**, not a repo. Passing the repo (`claude plugin install enalbenerraw/blanewarrene`) fails with "not found in any configured marketplace". That wrong form was published in the README and here until 2026-08-07; verify any install instruction by running it before publishing it.

Installing or updating does not affect a running session. Run `/reload-plugins` to apply, which is lighter than the session restart the CLI help suggests.

If you add more plugins to the repo over time, add them as additional entries in `marketplace.json`.

## Working conventions

### Pre-flight checks before committing plugin changes

Run these against the plugin you touched. The release workflow runs the same checks; catching them locally avoids a failed CI on tag push.

```bash
PLUGIN=plugins/<plugin-name>

# 1. JSON manifests parse
python3 -m json.tool $PLUGIN/.claude-plugin/plugin.json > /dev/null
python3 -m json.tool .claude-plugin/marketplace.json > /dev/null

# 2. No em dashes anywhere in the plugin (non-negotiable style rule)
grep -rn "—" $PLUGIN/ && echo "FAIL: em dashes found"

# 3. Every skill has frontmatter
for f in $PLUGIN/skills/*/SKILL.md; do
  head -5 "$f" | grep -q "^name:" || echo "FAIL: missing frontmatter in $f"
done
```

### Adding a new plugin to this repo

The `product-in-acquisitions-os` plugin is the reference layout. Mirror its shape rather than improvising.

1. **Scaffold** under `plugins/<new-plugin>/` with `.claude-plugin/plugin.json`, a `README.md`, a `CHANGELOG.md` seeded with a `[0.1.0]` section, and one or more `skills/<skill-name>/SKILL.md` files. Put templates Claude reads at runtime under `skills/<skill-name>/references/`.
2. **Apply author conventions** (see top of this file): no em dashes, CxO tone, attribution footer on produced deliverables, imperative voice in SKILL.md bodies.
3. **Register in the marketplace** by adding an entry to `.claude-plugin/marketplace.json`.
4. **Add a release workflow** at `.github/workflows/release-<short-name>.yml`, triggered on `<short-name>-v*`. Copy `release-pia.yml` or `release-interview.yml` as a template and update the plugin path, prefix-strip pattern (`${GITHUB_REF_NAME#<short-name>-v}`), artifact names, and release body.
5. **Document the new tag prefix** in the Versioning and release process table above.
6. **Cut the first release** once the plugin is on `main`: validate with `claude plugin tag --dry-run plugins/<new-plugin>`, then create and push the short-prefix tag (`<short-name>-v<version>`) the workflow listens on.

### Updating an existing plugin

1. Make changes on a branch or directly on `main` (the repo is solo-maintained).
2. Bump the `version` field in **both** the plugin's `plugin.json` and the matching entry in `.claude-plugin/marketplace.json`. Both must agree, or the marketplace resolver will keep serving the old version.
3. Add a matching section to the plugin's `CHANGELOG.md` in the same commit as the version bump. Every plugin has one, following Keep a Changelog 1.1.0 and semver. Use `## [<version>] - <YYYY-MM-DD>` with `### Added`, `### Changed`, `### Fixed`, or `### Removed` subsections. If a change ships without a version bump, put it under `## [Unreleased]` so the next release can promote it.
4. Run the pre-flight checks above.
5. Commit with a descriptive message in the existing style (`Add X`, `Update Y`, `Fix Z`).
6. Push to `main`. Validate the manifests agree with `claude plugin tag --dry-run plugins/<plugin-name>` from the repo root (the right place to catch version skew), then create and push the short-prefix tag (`<short-name>-v<version>`) the release workflow triggers on. Do not push the `<plugin-name>--v<version>` tag the command would create; it does not match any workflow trigger.

## What NOT to do

- Do not modify the SKILL.md files unless I explicitly ask. They have been hand-tuned for tone and trigger phrasing.
- Do not add em dashes anywhere. Run a `grep -r "—" plugins/product-in-acquisitions-os/` check before committing.
- Do not regenerate template content. The 25 reference templates under `skills/*/references/` are the source of truth.
- Do not change the attribution footer format.

## Related external assets

- Framework PDF: `The-90-Day-Product-Integration-Framework (1).pdf` (in author's local Cowork folder, not in repo)
- Substack: blanewarrene.substack.com (syndication channel, linked from the root README). It no longer distributes the plugins exclusively: all three are MIT as of 2026-08-07, so anyone may redistribute them.
- Eventual Teachable course: outline staged in author's Cowork folder, not yet in repo

## Contact

Blane Warrene · blane@blanewarrene.com

## Skill routing

When the user's request matches an available skill, invoke it via the Skill tool. When in doubt, invoke the skill.

Key routing rules:
- Product ideas/brainstorming → invoke /office-hours
- Strategy/scope → invoke /plan-ceo-review
- Architecture → invoke /plan-eng-review
- Design system/plan review → invoke /design-consultation or /plan-design-review
- Full review pipeline → invoke /autoplan
- Bugs/errors → invoke /investigate
- QA/testing site behavior → invoke /qa or /qa-only
- Code review/diff check → invoke /review
- Visual polish → invoke /design-review
- Ship/deploy/PR → invoke /ship or /land-and-deploy
- Save progress → invoke /context-save
- Resume context → invoke /context-restore
- Author a backlog-ready spec/issue → invoke /spec
