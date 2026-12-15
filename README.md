![Turn a Notion Template Into a Digital Product Business](header.png)

# Notion Template Launchpad

**From Notion template idea to live Pocketsflow checkout — in one Claude Code session.**

A Claude Code skill that positions the template, builds the Notion workspace with Notion MCP, QAs it like a product, writes the listing, and creates the Pocketsflow product + checkout. You approve the publish.

[![License: MIT](https://img.shields.io/badge/license-MIT-black.svg)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757.svg)](https://code.claude.com/docs/en/skills)
[![Notion MCP](https://img.shields.io/badge/Notion-MCP-000000.svg)](https://developers.notion.com/guides/mcp)
[![Pocketsflow MCP](https://img.shields.io/badge/Pocketsflow-MCP-6c47ff.svg)](https://docs.pocketsflow.com/api-reference/mcp-server)

---

## The problem

Most "sell Notion templates" advice stops at a checklist. Most Notion skills stop at a database. Nobody connects the two:

- You still have to design the product.
- You still have to build every database, view, relation, and sample row.
- You still have to QA it, write the listing, price it, and set up checkout.
- And you still have to guess whether it is actually good enough to sell.

This skill is the missing pipeline. It executes the work, shows its evidence, and stops at the decisions that should be yours.

---

## What it does

| Phase | Output |
|---|---|
| **Position** | A narrow audience, promise, name, price, and archetype — approved before building |
| **Blueprint** | Pages, 3–5 databases, relations, rollups, formulas, views, sample data, out of scope |
| **Build** | A real Notion workspace with a dashboard, linked databases, realistic sample rows, and a Start Here guide |
| **QA** | 40 checks, blockers separated from polish, with evidence — not "looks good to me" |
| **Package** | Listing title, subtitle, HTML description, FAQ, 5-shot screenshot storyboard, pricing, launch plan |
| **Launch** | Pocketsflow draft product, launch discount, explicit publish gate, verified checkout link, optional email draft |
| **Resume** | `template-manifest.json` with IDs, URLs, QA status, and the next step |

One skill, four modes: **build**, **launch**, **audit**, **refresh**.

---

## Demo (illustrative)

```text
You: Build me a Notion template I can sell to freelance designers. Around $39.

Claude: Build mode. Quick positioning first — six questions, then I'll show you
        three angles and a blueprint before I touch Notion.

        [answers]

        Recommended: Freelance Client OS — every client, project, task, and
        unpaid invoice on one screen. $39. 4 databases. 10-minute setup.
        Approve or adjust?

You: Approved. Build it.

Claude: Blueprint approved. Building the root page, then Clients → Projects →
        Tasks → Invoices. I'll seed 46 realistic rows, create the dashboard
        views, and read everything back.

        ... 18 minutes later ...

        Build-side QA: everything testable before handoff passes, 12/14 polish.
        Duplicate-link, sales, and launch checks are pending until the link,
        listing, screenshots, and draft product exist. Two small fixes are
        queued. Listing copy and a 5-shot storyboard are in listing.md.

        To make it sellable, open the page → Share → Publish → enable
        "Allow duplicate as template" → copy the link and paste it here.

You: [pastes link]

Claude: Pocketsflow is connected in test mode. I'll create a draft URL product
        at $39, with LAUNCH20 (20%, 7 days). Nothing is public yet.

        [draft preview]

        Publish? Say "publish" and I'll make it live, then create and verify
        the checkout link.

You: Publish.

Claude: Live. Product page: ...
        Checkout: ...
        LAUNCH20 verified. Upload the 5 screenshots manually — Pocketsflow
        image uploads aren't available through MCP. Manifest updated.
```

A longer, step-by-step transcript lives in [`docs/demo.md`](docs/demo.md). It is illustrative; your links and timing will differ.

---

## Requirements

| Requirement | Needed for | Notes |
|---|---|---|
| **Claude Code** | Everything | Latest version recommended |
| **Notion MCP** | Build, audit | OAuth; the connection must be able to write to the destination page |
| **Pocketsflow MCP** | Launch | OAuth; test mode recommended for the first run |
| **Web access** | Verification, refresh | Optional; the skill marks URLs unverified when unavailable |

No API keys are required. Never paste a key into the chat, a file, or a commit.

### Connect the MCP servers

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
claude mcp add --transport http pocketsflow https://www.pocketsflow.com/mcp
```

Then run `/mcp` inside Claude Code to complete OAuth for each server.

- Notion: choose the workspace that owns the destination page.
- Pocketsflow: the **test/live mode is fixed when you consent**. Choose test mode for your first run. You can reconnect in live mode later.

---

## Install

### Option 1 — Claude Code plugin (recommended)

```text
/plugin marketplace add berlified/Notion---PF
/plugin install pocketsflow@pocketsflow-skills
```

Run `/reload-plugins` (or restart Claude Code) if the skill does not appear immediately. The skill is namespaced as `pocketsflow:notion-template-launchpad`; it also triggers automatically from the description.

### Option 2 — manual install

```bash
git clone https://github.com/berlified/Notion---PF.git
mkdir -p ~/.claude/skills
cp -R Notion---PF/skills/notion-template-launchpad ~/.claude/skills/
```

Restart Claude Code. The skill is available as `/notion-template-launchpad`.

### Option 3 — project-local

Copy `skills/notion-template-launchpad` into `.claude/skills/` in a project and commit it. Useful for a team that wants a shared workflow.

---

## Quickstart

### Build a template

```text
Build me a Notion template I can sell to freelance designers.
Price around $39. New private page. Walk me through the decisions.
```

The skill asks at most six intake questions, shows a positioning brief and a blueprint, waits for approval, then builds. It will not create a Pocketsflow product unless you ask.

### Launch an existing template

```text
Launch my Client OS template on Pocketsflow for $39.
Here's the duplicate link: https://www.notion.so/...
Create a draft first and show me everything before publishing.
```

### Audit a template

```text
Audit this Notion template for sale: https://www.notion.so/...
Tell me what blocks a launch, what's polish, and what you'd fix first.
```

### Refresh the market research

```text
Refresh the positioning research. It's been four months.
Show me what changed and propose a diff before editing the reference.
```

---

## What is automated vs. manual

| Step | Automated | Manual / gated |
|---|---|---|
| Positioning and naming | Drafts options and a recommendation | You choose |
| Notion databases, properties, relations, rollups | Yes, with readback | — |
| Views (table, board, calendar, timeline, gallery) | Yes, via the view DSL | Visual check |
| Sample data | Yes, realistic and linked | You delete or replace it |
| Dashboard and Start Here | Yes | Visual/mobile check |
| Structural QA | Yes | — |
| Visual/mobile QA | Cannot see rendered Notion | You confirm |
| Listing copy, FAQ, storyboard | Yes | You edit and approve |
| Notion duplicate link | **No MCP tool exists** | You create it in Notion |
| Pocketsflow product, price, discount | Yes, as a draft | You publish |
| Product gallery screenshots | **No MCP upload** | You upload 3–5 images |
| Checkout link | Yes, after publish | You test it |
| Launch email | Draft only | You send |
| Database "New page" templates, buttons, synced blocks | **No MCP tool** | Optional manual polish |

The skill says "manual" when it is manual. It does not fake a capability.

---

## How it works

```text
Idea
  → Position (audience, promise, price, name)
    → Blueprint (pages, databases, relations, views, data)
      → Build (Notion MCP, verified)
        → QA (build-side blockers vs. polish)
          → Package (listing, screenshots, launch plan)
            → Draft product (Pocketsflow, published: false)
              → Pre-publish QA (all 24 blockers)
                → Publish gate (explicit human "publish")
                  → Checkout + launch assets
```

The **manifest** is the backbone. It records the root page, databases, views, QA results, listing fields, product ID, checkout URL, and discount — so you can close the laptop and resume in a new session.

```json
{
  "status": "qa_passed",
  "template": { "name": "Freelance Client OS", "price": 39 },
  "notion": { "root_page_url": "..." },
  "qa": { "phase": "prepublish", "passed": true, "blockers": 0 },
  "pocketsflow": { "product_id": "...", "published": false }
}
```

See a complete worked example in [`examples/freelance-client-os/`](examples/freelance-client-os/): blueprint, manifest, listing, and QA report.

---

## Safety

- **Draft first.** Every product is created with `published: false`. Publishing requires an explicit "publish."
- **Test mode first.** The connection mode is checked before any write. Live mode is called out.
- **No secrets.** OAuth only. The skill never asks for or writes an API key.
- **No surprise sends.** Launch emails are drafted; `send_post` requires a separate confirmation.
- **No destructive edits.** Existing pages are preserved; deletions require confirmation.
- **No fake proof.** No invented reviews, sales counts, urgency, or income claims.
- **No copying.** Bestsellers are studied for patterns, not reproduced.
- **Honest gates.** The duplicate link, screenshots, visual QA, and publish are human steps.

If something goes wrong, the skill stops and tells you what is public, what is not, and what to do next. See [`SECURITY.md`](SECURITY.md).

---

## Repository structure

```text
.
├── .claude-plugin/
│   ├── marketplace.json
│   ├── plugin.json
│   └── icon.png
├── skills/
│   └── notion-template-launchpad/
│       ├── SKILL.md
│       └── references/
│           ├── positioning.md
│           ├── archetypes.md
│           ├── notion-design.md
│           ├── notion-build.md
│           ├── pocketsflow-launch.md
│           ├── qa.md
│           ├── listing-copy.md
│           └── market-scan.md
├── examples/
│   └── freelance-client-os/
├── evaluations/
├── docs/
│   ├── demo.md
│   └── design-notes.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
└── CHANGELOG.md
```

The skill uses **progressive disclosure**: `SKILL.md` is the router and the hard rules; the references hold the depth and are loaded only when a phase needs them. The original scope and architecture rationale are in [`docs/design-notes.md`](docs/design-notes.md).

---

## FAQ

**Does it work without Notion MCP?**
No for build/audit. You can still use launch mode if you already have a duplicate link and listing copy.

**Does it work without Pocketsflow MCP?**
Yes for build, QA, audit, and packaging. It stops before launch and gives you the connection command.

**Will it publish automatically?**
No. It creates a draft and waits for an explicit "publish." If you ask it to launch end-to-end, it will still show the publish summary first.

**Can it upload product screenshots?**
No. Pocketsflow image uploads use multipart, which the MCP does not expose. The skill produces a 5-shot storyboard and tells you exactly what to upload.

**Can it create the Notion duplicate link?**
No. Notion's MCP does not create public share or duplicate links. The skill gives you the exact Share → Publish → Allow duplicate steps and verifies the link after you paste it.

**Does it copy best-selling templates?**
No. It studies structure and complaints, then builds an original product. Copying content or listing copy is against the skill's rules.

**Can I sell on Gumroad or Etsy instead?**
Yes for build, QA, listing, and pricing. The launch automation is Pocketsflow-specific; the listing guidance includes platform adaptations.

**Does it work in Cursor or Codex?**
The instructions are client-neutral, but the tool names and OAuth flow are Claude Code's. Other clients need equivalent Notion/Pocketsflow MCP tools.

**Do I need a paid Notion plan?**
Usually no. Some view types or cross-database features may have plan limits; the skill avoids depending on Business/Enterprise-only SQL.

**Why Pocketsflow?**
Because it has an MCP server that can create products, discounts, checkout sessions, and launch emails — which makes the end-to-end pipeline possible. Use whatever store you like for the build; the launch playbook is written for Pocketsflow.

---

## Contributing

Issues and PRs are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before changing the skill. The most useful contributions are:

- A new archetype with a real schema and sample-data plan.
- An evaluation for a failure mode you hit.
- A fix for MCP schema drift.
- A clearer manual gate or safety check.

Run the evaluations against a sandbox account before opening a PR. Never include real customer data, API keys, or private Notion links.

---

## License

MIT — see [`LICENSE`](LICENSE).

Built for creators who would rather ship a product than read another thread about shipping a product.

---

**Ready?** Connect Notion and Pocketsflow, then paste this into Claude Code:

> Build me a Notion template I can sell. Ask me the positioning questions first, then show me the blueprint before you build anything.
