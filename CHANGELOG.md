# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.1] — 2026-12-15

### Fixed

- Reconciled the manifest status ladder with the QA workflow: `built` → `listed` (draft product exists) → `qa_passed` (all 24 pre-publish blockers pass) → `live` (checkout and thank-you delivery verified).
- Build mode now ends at `built`. Pre-publish QA runs after the Pocketsflow draft exists, in launch mode, before the publish gate.
- Clarified that launch mode runs pre-publish QA before publishing and Launch QA (#34–35) before setting `live`.
- Updated the worked example, README, demo, and evaluations to the same transitions.

## [1.0.0] — 2026-12-15

### Added

- **Core skill** `notion-template-launchpad` with four modes: `build`, `launch`, `audit`, `refresh`.
- **Positioning playbook** with a dated 2026 market snapshot, niche scoring, pricing ladder, validation protocol, and launch strategy.
- **Six archetypes**: Freelance Client OS, Content Creator OS, Student Semester OS, Job Search CRM, Personal Finance Dashboard, Solopreneur CRM.
- **Notion design system**: dashboard wireframe, visual lanes, Start Here page, view recipes, mobile rules, empty states.
- **Notion build playbook**: tool order, relations/rollups/formulas, view DSL, sample data, async handling, readback, failure fixes, manual gates.
- **Pocketsflow launch playbook**: preflight, draft-first product payload, discounts, explicit publish gate, checkout verification, launch email draft, post-launch checklist.
- **40-check QA gate** with blockers, polish, human sign-off, and a 10-minute buyer smoke test.
- **Listing copy system**: title/subtitle formulas, HTML description, FAQ bank, 5-shot storyboard, pricing, launch calendar, platform variants.
- **Market refresh protocol** with sources, capture tables, and a dated diff.
- **Worked example**: `examples/freelance-client-os/` with blueprint, manifest, listing, and QA report.
- **Four evaluations**: build from scratch, launch existing, audit weak template, failure modes.
- **Plugin packaging**: `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` for one-command install.
- **Docs**: README, demo transcript, contributing guide, security policy, MIT license.

### Safety

- Products are always created with `published: false`.
- Publish, send, refund, delete, and destructive edits require explicit confirmation.
- Test mode is recommended and the connection mode is checked before writes.
- Manual gates (duplicate link, screenshots, visual QA) are stated plainly.
- No API keys; OAuth only.

[1.0.0]: https://github.com/berlified/Notion---PF/releases/tag/v1.0.0
[1.0.1]: https://github.com/berlified/Notion---PF/releases/tag/v1.0.1
