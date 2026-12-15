# Design notes

> Historical scope and architecture notes from the v1 design (December 15, 2026). The shipped skill is in [`../skills/notion-template-launchpad/`](../skills/notion-template-launchpad/). The options marked "recommended" below were adopted for v1.0.0; this file is kept for rationale and future roadmap context, not as current user documentation.

---

## 1. Verdict

**Build it — but as an execution pipeline, not a knowledge pack.**

The winning angle for Pocketsflow is the one nobody else occupies:

> **Idea → built Notion template → QA'd product → live Pocketsflow checkout, in one Claude Code session.**

Not "help me design a Notion database." Notion already ships official skills for that. Not "advice about selling templates." There are prompt-essay skills for that, and they name Gumroad. The differentiated artifact is a skill that **actually builds the workspace with Notion MCP and actually creates the product, checkout, and launch offer with Pocketsflow MCP** — with a quality gate between the two.

For Pocketsflow, this is developer marketing with a direct conversion path: their best-performing SEO guide ("How to Sell Notion Templates in 2026") becomes executable, and every run ends in a Pocketsflow product.

**One-sentence scope:** *A Claude Code skill that takes a creator from a niche idea to a sellable, QA-passed Notion template and a live Pocketsflow checkout — safely, in one session.*

---

## 2. Why now: the capability unlock is real

| Capability | Status (verified Dec 2026) | Why it matters |
|---|---|---|
| Notion `notion-create-database` | Creates DB + data source + initial view | Core build primitive |
| Notion `notion-create-view` | Table, board, list, calendar, timeline, gallery, form, chart, map, dashboard; filters/sorts/grouping/display DSL; inline linked views via `parent_page_id` | Makes a *polished* template possible, not just a DB |
| Notion `notion-update-data-source` | Properties, options, formulas, page layout | Schema iteration without rebuilds |
| Notion pages | Icons (emoji/URL), covers, markdown content, async writes, readback | Visual polish + reliability |
| Notion `notion-query-data-sources` | Rows mode + SQL | Verification and sample data |
| Pocketsflow MCP | 300+ tools: `create_product`, `create_checkout_session`, `create_discount`, `create_post`/`send_post`, upsells, bundles, flash sales, A/B tests | Complete sell-side execution |
| Pocketsflow product type `url` | Delivers a link (the Notion duplicate link) — **no file upload needed** | Removes the biggest MCP gap |
| Pocketsflow draft products | `published: false` on create | Safe build-then-confirm flow |

A year ago, database views could not be created through the API at all, which made "build a template with MCP" structurally broken. That constraint is gone. The timing is the unlock.

**Important nuance:** the Pocketsflow MCP mirrors the public REST API, so tool arguments follow the REST schema. `create_product` accepts `productType: "url"`, `url`, `thumbnail` (image URL), `description` (HTML), `price`, `compareAtPrice`, `published`, `ctaText`, `thankYouText`, and more. Images/uploads still require `multipart/form-data`, which MCP does not expose — so product **gallery images are a manual step**, while the thumbnail can be a URL.

---

## 3. Competitive landscape: where the whitespace is

| Player | What they cover | Gap |
|---|---|---|
| **Notion official plugin / Cookbook skills** (~13 skills) | Database designer, semester organizer, project setup, meeting prep, knowledge capture, marketing campaigns, engineering wiki… | Building blocks only. No positioning, pricing, packaging, storefront, checkout, or launch. |
| **`notion-template-business`** (davila7/claude-code-templates, Apache-2.0) | Advisory: design, pricing, Gumroad/Lemon Squeezy, marketing | Prompt essay. No MCP execution. Gumroad-era advice. No QA, no artifact, no Pocketsflow. |
| **Notion API expert skills** | Blocks, properties, queries, integrations | Implementation detail, not a product workflow. |
| **Generic "template business" content** | Pricing guides, marketplace tips | Not agent-executable; no build or launch automation. |
| **This skill** | Positioning → archetype blueprint → Notion build → QA → listing copy → Pocketsflow product + checkout + discount + launch assets | — |

**Conclusion:** Do not compete with Notion's `database-designer`. **Complement it.** The skill should explicitly say: if a database-designer skill is installed, defer schema-level design decisions to it; this skill owns *product design, packaging, and selling*.

The market data should not be re-researched on every run. Bake a dated `positioning.md` and provide an optional **market-scan** maintenance mode. Live browsing on every build is slow, flaky, and produces inconsistent output.

---

## 4. Scope options evaluated

### Option A — Notion builder only
**Verdict: weak.** Commoditized by Notion's own skills. No Pocketsflow tie-in. Would not justify a repo on PF's GitHub.

### Option B — Pocketsflow launch only
**Verdict: useful but thin.** "Create a product and checkout" is already a sentence the PF MCP handles. No moat, no magic, no reason to install a skill.

### Option C — One end-to-end skill with modes **(recommended)**
**Verdict: strongest.** One install, one trigger surface, one story. Progressive disclosure keeps the context cost low. Modes: `build`, `launch`, `audit`, `refresh`. A shared manifest makes it resumable and auditable.

### Option D — Two-skill suite (builder + launcher)
**Verdict: clean architecture, weaker adoption.** Better composability for power users, but more install friction and a less crisp demo. Consider splitting later if the single skill grows past comfort.

**Recommend C for v1.** Structure the internals so a split into two skills is a refactor, not a rewrite.

---

## 5. The recommended product

**Repo:** `pocketsflow/notion-template-launchpad`
**Skill:** `notion-template-launchpad`
**Tagline:** *From Notion template idea to Pocketsflow checkout — built, QA'd, and live in one session.*
**License:** MIT
**Primary client:** Claude Code. Keep instructions client-neutral so Cursor/Codex can follow them later.

### Modes

| Mode | Trigger examples | Output |
|---|---|---|
| `build` | "Make me a Notion template for freelance designers" | Built workspace, seeded data, QA report, manifest, listing copy |
| `launch` | "Sell this template on Pocketsflow" / "Launch it" | Draft product, checkout link, launch discount, launch email draft, verification |
| `audit` | "Is this template good enough to sell?" / "Fix my template" | Scored audit, prioritized fixes, re-QA |
| `refresh` | "Update the market research" (maintenance) | Updated `positioning.md` with sources and dates |

### The manifest is the backbone

Every run writes `template-manifest.json` to the working directory:

```json
{
  "version": 1,
  "status": "built | listed | qa_passed | live",
  "template": { "name": "", "niche": "", "audience": "", "promise": "", "price": 0, "currency": "USD" },
  "notion": { "root_page_id": "", "root_page_url": "", "databases": [], "views": [] },
  "structure": { "pages": [], "databases": [], "relations": [], "rollups": [], "formulas": [] },
  "qa": { "passed": false, "checks": [] },
  "listing": { "title": "", "subtitle": "", "description": "", "faq": [], "screenshots": [] },
  "pocketsflow": { "product_id": "", "checkout_url": "", "product_url": "", "discount_code": "", "mode": "test" }
}
```

Why this matters: the build and launch phases can run in separate sessions; the skill can resume; the QA result is inspectable; the repo can ship a real example output. No existing template skill does this.

---

## 6. Skill architecture

```
notion-template-launchpad/
├── SKILL.md                      # router, intake, gates, hard rules (~250 lines)
├── references/
│   ├── positioning.md            # niches, 2026 pricing, validation protocol, anti-patterns
│   ├── archetypes.md             # 6–8 template archetypes with schemas
│   ├── notion-design.md          # visual system, dashboard layout, mobile
│   ├── notion-build.md           # MCP tool sequences, view DSL, async, limits, fallbacks
│   ├── pocketsflow-launch.md     # product schema, draft-first, checkout, discounts, email
│   ├── qa.md                     # 25-point pass/fail checklist
│   └── listing-copy.md           # description formulas, screenshot storyboard, launch plan
├── examples/
│   └── freelance-client-os/
│       ├── manifest.json
│       ├── blueprint.md
│       ├── listing.md
│       └── qa-report.md
├── evaluations/
│   ├── build-freelancer.md
│   ├── launch-existing.md
│   ├── audit-weak-template.md
│   └── failure-modes.md
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

### SKILL.md outline

1. **When to use / mode detection** — build vs launch vs audit vs refresh.
2. **Preflight** — confirm Notion MCP tools and Pocketsflow tools; check account mode; never ask for API keys; never assume a publishing permission.
3. **Intake** — max 6 questions: audience, painful job, current workaround, price tier, aesthetic, destination.
4. **Approval gates** — positioning plan, blueprint, publish. Cheap to review, expensive to undo.
5. **Build sequence** — parent page → databases → properties/relations → views → sample rows → dashboard → verify.
6. **QA gate** — no "ready to sell" until the checklist passes.
7. **Package** — listing copy, screenshot shot list, pricing, launch plan.
8. **Launch sequence** — draft product → discount → preview → explicit publish → checkout → verify.
9. **Hard rules** — see below.

### Hard rules (non-negotiable, encoded in the skill)

- Default to **test mode**. If the connection is live, say so before any write.
- **Never publish a product, send an email, or charge a card without explicit confirmation.**
- Never create a product as published by default — `published: false`, always.
- Never ask for or echo API keys. OAuth only.
- Never claim MCP created something it can't (database templates, public share links, button automations, synced blocks, image uploads).
- Never delete or overwrite user content without confirmation; preserve existing pages.
- No fake screenshots, reviews, or sales counts.
- Do not copy a best-selling template. Extract patterns, not content.

---

## 7. End-to-end journey (what the demo looks like)

1. User: *"I want to make and sell a Notion template for freelance designers."*
2. Skill proposes 3 narrow positions with price bands; user picks one.
3. Skill outputs a one-page blueprint: pages, 3–4 databases, relations, views, sample data, dashboard layout.
4. User approves. Skill builds in Notion: root page with icon/cover → databases → relations → inline dashboard views → 8–10 realistic sample rows → Start Here + FAQ pages.
5. Skill reads everything back, runs the 25-point QA, fixes what it can.
6. Skill writes listing copy + a 5-shot screenshot storyboard + a pricing recommendation.
7. Skill pauses: *"Open the page, check it, then create the duplicate link in Notion (Share → Publish → Copy link). Paste it here."*
8. User pastes the link.
9. Skill connects to Pocketsflow in test mode, checks account + subdomain, creates a **draft** URL product with the duplicate link, description, price, compare-at price, thumbnail, thank-you text.
10. Skill creates a launch discount (e.g., `LAUNCH20`, 20%, 7-day expiry).
11. Skill shows a preview summary and asks: **"Publish?"**
12. On confirmation: publish, create checkout session, verify the URL, return the product page + checkout link + discount.
13. Optional: draft a launch email and a tracked link; never send without confirmation.
14. Skill updates the manifest to `live` and prints a post-launch checklist (upload 3–5 screenshots, test purchase, link in bio, first-week plan).

The magic moment for the demo: **step 13's links** — a real product and checkout, created from a chat.

---

## 8. Hard constraints and manual gates (be honest in the skill)

| Constraint | Impact | Design response |
|---|---|---|
| No MCP tool for Notion database "New page" templates | Per-DB template buttons can't be created | Seed realistic sample rows; add a "Duplicate this example" instruction; list as a manual polish step |
| No MCP tool for page sharing / duplicate link | The sellable link is manual | Explicit gate: user creates it, pastes it into the manifest; product stays draft until then |
| Product gallery images require multipart upload | MCP can't upload screenshots | `thumbnail` as URL; output a 5-shot storyboard + exact upload checklist |
| `create_product` defaults to published | Risk of accidental listing | Always send `published: false`; publish only behind a gate |
| Checkout requires a published product + subdomain | Cannot generate checkout for a draft | Check subdomain in preflight; generate checkout after publish |
| Pocketsflow connection mode is fixed at OAuth consent | Test vs live confusion | Preflight checks mode via `get_account`; warn and stop on live |
| Notion cross-data-source SQL needs Business/Enterprise + Notion AI | Verification can fail on free plans | Use rows mode / fetch for QA; never depend on cross-DB SQL |
| Notion async writes and content parse limits | Large builds can partially fail | Use async + poll; split large page content; read back after writes |
| Pocketsflow rate limit 600 req/min | Bulk operations can throttle | Batch, sequence, and back off |
| Plans gate some PF features (payment plans, exit offers, etc.) | Feature-locked errors | Call `get_entitlements` first; degrade gracefully |

These constraints are not reasons to avoid the skill. They are the **reason the skill is valuable**: it encodes the workarounds instead of letting every user rediscover them.

---

## 9. OSS repo strategy

### The README is the product page

- Hero: *"From Notion template idea to Pocketsflow checkout — in one Claude session."*
- 30–60s demo GIF/video (the step-13 moment).
- Three bullets: builds the workspace, QAs it like a product, launches the checkout.
- Prerequisites: Claude Code; Notion MCP; Pocketsflow MCP (OAuth; test mode recommended).
- Install: copy the skill folder to `~/.claude/skills/` **or** install as a plugin (ship `.claude-plugin/plugin.json` + marketplace manifest for a one-command install).
- Quickstart prompt + expected output.
- Safety section: draft-first, test mode, confirmation gates.
- "How it works" phase diagram.
- FAQ: Does it work without Notion MCP? (launch/audit only) Without PF? (build only). Does it upload screenshots? (no — checklist). Will it publish automatically? (never).
- CTA: start selling on Pocketsflow (2% + processing, no monthly fee).
- License + contributing.

### Credibility artifacts

- `evaluations/` with four realistic scenarios and pass criteria (mirror Notion Cookbook's evaluation discipline).
- A real example manifest + QA report + listing copy.
- A changelog and versioned releases.
- Issue templates for "build failed," "MCP mismatch," "launch blocked."
- A `SECURITY.md` note: OAuth only, no keys, test mode first.

### Distribution plan

1. Publish repo under `Pocketsflow` GitHub org (MIT).
2. Announce with a demo video + the existing SEO guide updated: "Or let Claude build and list it."
3. Post to Claude Code / MCP communities, r/Notion, indie hacker channels.
4. Add it to the PF docs under "AI tools" next to the Claude Code setup page.
5. Track attribution with a PF tracked link / UTM on the README CTA.

---

## 10. Roadmap

### v1 — MVP (roughly 1 week)
- One skill, modes: build / launch / audit.
- 3 archetypes: freelance client OS, content calendar, student semester planner.
- Build + QA + listing copy + PF draft product + checkout + launch discount.
- Manifest, 4 evaluations, README + demo, MIT.
- Test-mode-first, publish gate.

### v1.1
- 6 archetypes (add job search, personal finance, solopreneur CRM).
- Bundle/upsell setup; launch email draft; tracked link.
- Screenshot shot list with image-generation prompts (optional image tool).
- Etsy/Gumroad listing variants for cross-listing.

### v2
- `refresh` mode with web research protocol and dated sources.
- "Improve from reviews/analytics" loop (PF reviews + sales data → next iteration).
- Multi-template bundle builder.
- Optional generalization to Canva/Figma templates (rename to `template-launchpad`).

---

## 11. Success metrics

| Category | Metric | Target |
|---|---|---|
| Activation | % of started builds reaching `qa_passed` | > 70% |
| Speed | Median time from prompt to checkout link | < 20 min |
| Quality | QA pass rate on first audit | > 60%, improving |
| Safety | Unauthorized publishes/emails | 0 |
| Adoption | Installs / stars / clones in 90 days | Baseline + trend |
| Business | PF signups attributed to the repo | Track via UTM/tracked link |
| Business | Products created and first sales | Track via PF product `createdAt` + orders |

---

## 12. Risks and mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| MCP schemas drift | Medium | Read current tool schemas at runtime; keep reference docs thin and link to live docs; evals catch breakage |
| Skill becomes a long prompt essay | High if unfocused | Hard cap SKILL.md; move all depth to references; enforce phase gates and a manifest |
| Users expect full automation | Medium | README and skill state the manual gates plainly (duplicate link, screenshots, publish confirmation) |
| Notion official skills overlap | Medium | Position as the productization layer; defer schema design to `database-designer` when present |
| Accidental live publish | Low but severe | Test-mode default, `published: false`, explicit confirmation, preflight mode check |
| Marketplace policy / template piracy | Low | No copying; include a license/terms page in the template; advise on PF download limits |
| Skill sprawl / two-skill confusion | Medium | One skill for v1; split only if SKILL.md exceeds ~300 lines or modes diverge |

---

## 13. Decisions (resolved for v1.0.0)

All five were adopted as recommended:

1. **Name:** `notion-template-launchpad` (recommended), `notion-template-studio`, or `template-launchpad`.
2. **One skill or two:** one for v1 (recommended); split builder/launcher later if needed.
3. **Audience:** creators selling their own templates (recommended) vs agencies building for clients (v2).
4. **Distribution:** plugin install (recommended, one command) + copy-paste fallback.
5. **Default mode:** test mode (strongly recommended) with a live opt-in.

---

## Sources

- Notion MCP supported tools — https://developers.notion.com/guides/mcp/mcp-supported-tools
- Notion database/view reference — https://developers.notion.com/guides/mcp/tools-databases-reference
- Notion page reference — https://developers.notion.com/guides/mcp/tools-pages-reference
- Notion Cookbook skills (official patterns, including database-designer) — https://github.com/makenotion/notion-cookbook/tree/main/skills/mcp-clients
- Notion Claude Code plugin — https://github.com/makenotion/claude-code-notion-plugin
- Pocketsflow MCP server — https://docs.pocketsflow.com/api-reference/mcp-server
- Pocketsflow Claude Code setup — https://docs.pocketsflow.com/ai-tools/claude-code
- Pocketsflow product creation schema — https://docs.pocketsflow.com/api-reference/endpoints (Products section)
- Pocketsflow product types — https://docs.pocketsflow.com/selling/product-types
- Pocketsflow "How to Sell Notion Templates in 2026" — https://pocketsflow.com/blog/how-to-sell-notion-templates
- Pocketsflow GitHub org — https://github.com/pocketsflow
- Existing advisory skill — https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/productivity/notion-template-business/SKILL.md
- Claude Code skills documentation — https://code.claude.com/docs/en/skills
