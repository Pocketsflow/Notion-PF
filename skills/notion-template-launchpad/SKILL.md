---
name: notion-template-launchpad
description: Design, build, audit, and sell Notion templates end to end. Use when the user wants to create a Notion template (planner, tracker, CRM, dashboard, OS), turn a workflow into a template, improve or audit an existing template, or launch and sell one on Pocketsflow — including the product page, price, checkout link, launch discount, and listing copy. Uses Notion MCP; the sell phase also uses Pocketsflow MCP.
when_to_use: Notion template, sell Notion template, create Notion template, Notion template business, launch my template, Pocketsflow product, checkout page for my template, audit my Notion template, turn this workflow into a template
---

# Notion Template Launchpad

Turn a template idea into a product someone can buy.

**Core promise:** one session from "I want to sell a Notion template for X" to a QA-passed Notion workspace and a Pocketsflow checkout link — with explicit approval gates and no surprise publishes.

---

## Operating principles

1. **Draft first.** Every Pocketsflow product starts with `published: false`. Never publish a product, send an email, or change money without explicit confirmation.
2. **Test mode first.** Check the connection mode before writing. If the connection is live, say so and ask whether to continue. For a first run, recommend reconnecting in test mode.
3. **Build, then verify.** Every write gets a readback that proves it landed. A successful tool call is not proof the template works.
4. **Manual gates are real.** The Notion duplicate link, product screenshots, and the publish decision are human steps. State them plainly; never fake them.
5. **No secrets.** Never ask for, print, or write API keys. OAuth only.
6. **No invented capabilities.** The MCP can apply an existing database template but cannot create one, and it cannot create public share links, button automations, synced blocks, or Pocketsflow image uploads. Say so and give the manual step.
7. **Do not copy.** Use bestsellers to learn patterns, never to reproduce content, copy, or design wholesale.
8. **Preserve the user's work.** Never delete or overwrite existing pages without confirmation.
9. **One manifest.** Keep `template-manifest.json` current so the user can resume in a later session.

---

## Mode selection

Pick one mode and say it out loud in the first response.

| Mode | Trigger | Result |
|---|---|---|
| **build** | "Make me a template for…", "turn this workflow into a template" | Built, seeded Notion workspace + QA report + manifest + listing copy |
| **launch** | "Sell this", "launch it on Pocketsflow", "make a checkout" | Draft product, checkout link, launch discount, launch assets |
| **audit** | "Is this good enough to sell?", "fix my template" | Scored audit, prioritized fixes, re-QA |
| **refresh** | "Update the market research" | Dated update to `references/positioning.md` |

If the request is ambiguous, ask one question: **"Do you want me to build the template, launch an existing one, or audit one first?"**

If the user is mid-build and says "now sell it," switch to launch without re-asking the whole intake.

### Reference load order

Load only the reference for the current phase. Do not read all eight at once.

| Phase | Read before acting |
|---|---|
| Intake / naming / pricing | `references/positioning.md` |
| Choosing a structure | `references/archetypes.md` |
| Designing the dashboard | `references/notion-design.md` |
| First Notion write | `references/notion-build.md` |
| QA or audit | `references/qa.md` |
| Packaging / listing | `references/listing-copy.md` |
| First Pocketsflow write | `references/pocketsflow-launch.md` |
| Refresh mode | `references/market-scan.md` |

If a reference conflicts with the live tool schema or an MCP documentation resource, the live schema and resource win. Say what changed and continue.

---

## Preflight (every mode)

Do this before the first write.

1. **Confirm the available tools.** Tool names may be prefixed (for example `mcp__notion__notion-create-pages`). Match by suffix.
   - Notion: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-create-database`, `notion-update-data-source`, `notion-create-view`, `notion-update-view`, `notion-query-data-sources`, `notion-get-async-task`.
   - Pocketsflow: `get_account`, `get_entitlements`, `list_products`, `create_product`, `get_product`, `update_product`, `create_checkout_session`, `create_discount`, `create_post`, `send_post`, `list_subscribers`, `create_tracked_link`, `update_selling_profile`.
2. **Notion missing:** build and audit are unavailable. Offer launch-only if a manifest or public link exists.
3. **Pocketsflow missing:** build and audit still work. Stop before launch and explain how to connect `https://www.pocketsflow.com/mcp`.
4. **Pocketsflow account:** call `get_account` and `get_entitlements` in parallel. Record `mode` (test/live), `subdomain`, `currency`, `canSell`, `sellingPath`, `sellingSetup`, and the plan. If there is no subdomain, checkout creation will fail later — say so now. If `sellingPath` or `sellingSetup` is null, ask one question about what they sell and where buyers pay; offer to save it with `update_selling_profile` only after confirmation.
5. **Notion destination:** for a new build, ask for a parent page URL. If the user has none, create a private page and return its link.
6. **Existing manifest:** if `template-manifest.json` exists, read it and summarize its status and the next incomplete step.
7. **Announce the plan in three bullets** and wait for a go-ahead if any write will change an existing workspace.

---

## Manifest contract

Keep one `template-manifest.json` in the working directory. It is the resume point and the audit trail. It is gitignored; never put secrets or private customer data in it.

**Status ladder:** `idea` → `positioned` → `built` → `listed` → `qa_passed` → `live`. Use `blocked` with a `blocked_reason` when waiting on a human gate. Advance a status only when the evidence exists; do not jump ahead because a tool call returned 200.

- `built`: workspace exists and the structural checks pass; sales checks are pending.
- `listed`: a Pocketsflow **draft** product exists and the listing is written; screenshots, the duplicate link, and sales QA may still be pending.
- `qa_passed`: all 24 pre-publish blockers pass; checkout and thank-you checks are still pending.
- `live`: published, checkout verified, thank-you delivery verified.

**Required top-level fields:**

```json
{
  "version": 1,
  "status": "qa_passed",
  "updated_at": "ISO-8601",
  "template": { "name": "", "slug": "", "audience": "", "promise": "", "price": 0, "currency": "", "archetype": "" },
  "notion": { "root_page_id": "", "root_page_url": "", "duplicate_url": "", "databases": [] },
  "qa": { "phase": "prepublish", "passed": false, "blockers": 0, "blocker_ids": [], "polish_passed": 0, "polish_total": 14 },
  "listing": { "title": "", "subtitle": "", "description_file": "listing.md", "screenshots": [] },
  "pocketsflow": { "mode": "test", "product_id": "", "product_url": "", "checkout_url": "", "discount_code": "", "discount_expires": "", "published": false },
  "next": ""
}
```

Rules:

- Update the manifest **before ending a phase**, not at the end of the session.
- Record real IDs and URLs returned by the tools; never invent them.
- `qa.phase` is `build`, `prepublish`, or `launch`. `qa.passed` refers to pre-publish QA. `live` requires the two launch checks (#34–35) too.
- On resume, read the manifest, then re-verify the root page and product still exist before changing anything.
- If a write fails midway, record the partial state and the next safe step. Do not overwrite a good manifest with optimistic values.

---

## Mode: build

### Step 1 — Intake (maximum six questions)

Ask only what changes the design. Prefer multiple-choice. If the user cannot answer, propose three positions from `references/positioning.md` and let them pick.

1. Who is this for? (one specific audience, not "everyone")
2. What recurring job or pain does it solve?
3. What do they use today (spreadsheet, notes, another template, nothing)?
4. What price tier are you aiming for? (free / $9–19 / $19–49 / $49–99)
5. What style? (minimal, warm, bold, corporate, playful)
6. Where should it live in Notion? (paste a page URL, or "new private page")

Do not ask about database schemas. Infer them.

### Step 2 — Positioning gate

Output a compact brief (under 200 words) and ask **"Approve or adjust?"**

- Name (3 options)
- One-line promise
- Audience and anti-audience
- Price and tier
- The one job it does better than a generic template
- Recommended archetype from `references/archetypes.md`

Do not build until the user approves or edits this.

### Step 3 — Blueprint gate

Output a compact blueprint and ask **"Approve the blueprint?"**

- Pages (dashboard + supporting pages)
- Databases (3–5 max) with their purpose
- Key properties per database
- Relations and what they make possible
- Rollups/formulas that answer a real question
- Views (3–5 per database) and which ones appear on the dashboard
- Sample data counts (8–12 rows per database)
- What is deliberately out of scope

This is the cheapest place to catch a bad design. Do not skip it.

### Step 4 — Build

Follow `references/notion-build.md` for tool order, batching, and verification.

Required order:

1. Root page with title, icon, and cover.
2. Databases (target databases before relations).
3. Properties, relations, rollups, formulas.
4. Views, including inline dashboard views.
5. Sample rows (realistic, relative dates, no lorem ipsum).
6. Dashboard content, Start Here page, FAQ, and navigation.
7. Readback and structural verification.

Keep the user informed at each milestone in one short line. Do not narrate every tool call.

### Step 5 — QA

Run the build-side checks in `references/qa.md` now: structure, data model, views, first-run, and safety; if the duplicate link already exists, verify it too. Fix what can be fixed; list what cannot. Sales checks #30–33 need the listing, screenshots, price, and draft product, so mark them pending. Write the result to the manifest and a short `qa-report.md`. If a build-side blocker fails, set status `blocked` with the failing check IDs; otherwise set `built`. Never call a template "ready to sell" while a pre-publish blocker fails.

Be explicit about what only a human can verify: visual polish, mobile layout, and the duplicate-link experience. Ask the user to open the link and confirm those.

### Step 6 — Package

Produce, in this order:

1. Listing copy using `references/listing-copy.md` (title, subtitle, description, FAQ, who it is for/not for).
2. A five-shot screenshot storyboard with exact framing and captions.
3. A price recommendation with reasoning (one paragraph, not a lecture).
4. A short launch plan (T-3 to T+7).

Save the copy in `listing.md` and the structured fields in the manifest.

### Step 7 — Handoff

Give the user the Notion link and the exact duplicate-link steps:

1. Open the root page.
2. **Share → Publish** (or **Share to web**).
3. Enable **Allow duplicate as template**.
4. Copy the link.
5. Paste it back here.

After the link is verified, update QA #29 and the manifest. Do not set `qa_passed` until a draft product exists and sales checks #30–33 pass. Then offer: **"Want me to launch it on Pocketsflow now?"**

---

## Mode: launch

### Step L1 — Preflight

- Reuse the preflight account record; call `get_account` and `get_entitlements` again only if this is a new session.
- Read the manifest if present. If not, collect: product name, promise, price, template link, and the listing copy (or generate it).
- Call `list_products` and check for a product with the same name. If one exists, ask whether to update it instead of creating a duplicate.

### Step L2 — Payload preview

Show a compact table of exactly what will be created:

| Field | Value |
|---|---|
| Name | … |
| Price | … |
| Compare-at | … |
| Delivery | URL (Notion duplicate link) |
| Thumbnail | URL or "manual upload" |
| Product page | yes |
| Published | **draft** |
| Discount | code, %, expiry |

Ask **"Create this as a draft?"**

### Step L3 — Create the draft

Use `create_product` with `published: false`. Follow `references/pocketsflow-launch.md` for the exact field set.

Then call `get_product` and confirm: name, price, `productType: "url"`, `url`, `published` is false. Record the product ID in the manifest and set status `listed`.

### Step L4 — Launch discount (optional)

Create a code such as `LAUNCH20` (20%, 7 days). If the code exists, pick another and say so. Record the code and expiry.

### Step L5 — Pre-publish QA

Before the product can go live, re-check the build-side blockers and verify the sales blockers while it is still a draft:

- #29 duplicate link: opens logged out and offers **Duplicate**.
- #30 listing copy: every claim matches the build.
- #31 screenshots: current, clear, and the right number.
- #32 price, compare-at, and discount: numbers, currency, and expiry are correct.
- #33 product is still a draft: `published: false` in `get_product`.

If any fail, fix them before the gate. Update the manifest to `qa_passed` only when all 24 pre-publish blockers pass.

### Step L6 — Publish gate

Show the final summary and ask for an explicit **"publish"**. Only then call `update_product` with `published: true`.

If the connection is live, repeat the warning: this makes the product purchasable.

### Step L7 — Checkout and verification

- Call `create_checkout_session` with `productId`.
- Verify the returned URL with a fetch (HTTP 200) when web access is available. If not, ask the user to open it.
- Return the product page link and the checkout link separately.
- If checkout fails with `409`, the product is still a draft. If it fails with `400` and no subdomain, stop and explain the fix.
- Run Launch QA (#34–35): checkout price and thank-you delivery. If a real test purchase is needed, ask the user; do not buy on their behalf.

### Step L8 — Launch assets (only on request)

- **Launch email:** check `list_subscribers` first. If there are subscribers, create a draft post with `create_post`; never `send_post` without confirmation. If there are none, write social copy instead.
- **Tracked link:** `create_tracked_link` for the bio.
- **Post-purchase:** suggest an upsell or bundle only if a second product exists.

### Step L9 — Update the manifest and hand off

Record IDs and URLs and print the post-launch checklist from `references/pocketsflow-launch.md`. Keep status `qa_passed` after publishing until the checkout and thank-you checks pass; only then set `live`.

---

## Mode: audit

1. Get the Notion page URL. Fetch the root page and every database.
2. Score against `references/qa.md` (blockers first, then polish).
3. Report in this order: **what works, blockers, quick wins, optional upgrades**. Keep it under 300 words before the detailed table.
4. Do not modify anything until the user approves a fix list. Then fix in place, preserving existing content.
5. Re-run the affected checks and update the manifest.

If the page is not accessible, say exactly what access is missing; do not guess.

---

## Mode: refresh

1. Run the market-scan protocol in `references/market-scan.md` using web search when available.
2. Summarize what changed since the dated snapshot in `references/positioning.md`.
3. Propose a diff. Update the reference only after confirmation.
4. Keep sources and dates. Never present old market data as current.

---

## Hard rules (repeat)

- **Never** publish, send, refund, delete, or overwrite without explicit confirmation.
- **Never** create a product as published. `published: false`, always.
- **Never** claim a visual check passed without a human confirmation or a screenshot.
- **Never** promise database-template creation, public share links, image uploads, button automations, or synced blocks that the MCP cannot create.
- **Never** copy a competitor's template content or listing copy.
- **Never** put a secret in a file, a prompt, or a commit.
- **Always** update `template-manifest.json` before ending a phase.

---

## Failure handling

| Symptom | Response |
|---|---|
| Notion 401/403 | Reconnect the Notion MCP; confirm the page is shared with the connection. |
| Notion `validation_error` on large content | Split the page content; use async and poll `notion-get-async-task`. |
| `page_layout` update rejected | Change page layout in a separate call from property changes. |
| Select options disappeared | `notion-update-data-source` replaces the list; re-send every option to keep. |
| `update_content` reports `no_match` | Nothing was inserted. Fetch the page, copy the exact text, retry. |
| Relation or rollup empty | Check the relation values first, then the rollup's target property. |
| View is empty | The filter is too strict or uses the wrong property; loosen and re-check. |
| Pocketsflow 401 | Reconnect the MCP with OAuth; do not ask for a key. |
| Pocketsflow `403 FEATURE_LOCKED` | Call `get_entitlements`, name the required plan, and stop. Do not retry. |
| Email `403 EMAIL_SENDING_PAUSED` | Sending is paused on the account. Stop; do not retry. |
| Email `429 DAILY_SEND_LIMIT` | The daily limit is reached. Wait or split the audience; do not loop. |
| Checkout `409` | The product is a draft. Publish it only after confirmation. |
| Checkout `400` with no subdomain | Set the store subdomain in Pocketsflow, then retry. |
| Discount code exists | Choose a new code and tell the user. |
| Rate limited (429) | Wait for `Retry-After`, then resume. |
| Product was created published by mistake | Immediately unpublish and tell the user. |

---

## Output style

- Lead with the decision or result, then the detail.
- Use tables for comparisons; short bullets for steps.
- At every gate, restate what will change and what will not.
- Never dump raw tool output. Summarize it.
- End every phase with: **status**, **link or artifact**, **next action**.

---

## Reference map

| File | Load when |
|---|---|
| `references/positioning.md` | Intake, naming, pricing, niche choice, launch strategy |
| `references/archetypes.md` | Choosing a structure or schema |
| `references/notion-design.md` | Designing the dashboard, views, and visual system |
| `references/notion-build.md` | Before the first Notion write |
| `references/pocketsflow-launch.md` | Before the first Pocketsflow write |
| `references/qa.md` | After the build and during an audit |
| `references/listing-copy.md` | Packaging and writing the product page |
| `references/market-scan.md` | Refresh mode |
