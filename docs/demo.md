# Demo: idea → built template → live checkout

> **Illustrative transcript.** Names, links, IDs, and timings are examples. A real run depends on your Notion workspace, Pocketsflow account, and MCP connection. The skill will show you its actual evidence at each gate.

This walkthrough shows the full pipeline for a freelance client management template. It is written as a conversation so you can see where the gates are.

---

## 1. The request

**You:**

> I want to make a Notion template I can sell to freelance designers. Around $39. I don't have a page yet. Walk me through it.

**Claude:**

> Build mode. Before I touch Notion, I'll narrow the product and show you a blueprint.
>
> Six quick questions:
> 1. Who exactly is this for — designers, developers, writers, consultants, or a mix?
> 2. What recurring job is most painful: finding project status, chasing invoices, planning the week, or something else?
> 3. What do they use today — spreadsheet, another app, paper, memory?
> 4. Price tier: $19–29, $29–49, or $49–99?
> 5. Style: minimal editorial, warm personal, bold studio, or corporate clean?
> 6. Where should it live — paste a Notion page URL, or should I create a new private page?

**You:**

> Freelance brand designers with 3–8 clients. Chasing invoices and knowing what's due is the worst. They use a spreadsheet plus Notion plus memory. $39. Minimal. New private page.

**Claude:**

> Got it. Three positions:
>
> 1. **Freelance Client OS** — clients, projects, tasks, and invoices on one screen. $39. Broad enough to sell, narrow enough to demo. *Recommended.*
> 2. **Invoice Chase** — a focused invoice tracker with overdue nudges. $19–29. Smaller, easier to launch, less defensible.
> 3. **Studio Week** — a weekly planning system for designers. $29. Nice ritual, but crowded.
>
> Recommended: **Client OS**, promise: "Every client, project, task, and unpaid invoice on one screen — so Friday admin takes 20 minutes, not two hours."
>
> Names: **Client OS**, **Freelance HQ**, **The Client Atlas**. I'd pick Client OS: it says the job and the audience.
>
> Approve or adjust?

**You:**

> Client OS. Approved.

---

## 2. The blueprint gate

**Claude:**

> Blueprint:
>
> **Pages:** Home, Start Here, Clients, Projects, Tasks, Invoices.
>
> **Databases:**
> - **Clients** — status, rate, last contact, total billed.
> - **Projects** — client, status, dates, budget, progress.
> - **Tasks** — project, status, priority, due, done.
> - **Invoices** — client, project, amount, status, due, days overdue.
>
> **Relations:** Projects → Clients; Tasks → Projects; Invoices → Clients and Projects.
>
> **Computed:** client total billed; project task count and progress; invoice days overdue; client check-in flag.
>
> **Views:** this week, active projects, unpaid invoices, clients to check in; boards for projects/tasks/invoices; a project timeline; a client table and board.
>
> **Sample data:** 6 clients, 8 projects, 24 tasks, 8 invoices — realistic, linked, with relative dates.
>
> **Out of scope:** time tracking, accounting, a sales CRM, a client portal.
>
> Approve the blueprint?

**You:**

> Yes. Build it.

---

## 3. Build

**Claude:**

> Building. I'll create the root page first, then the databases in dependency order, then views, sample rows, and the dashboard. I'll read everything back before I show you QA.

*The skill creates:*

- The root page with an icon and cover.
- Clients → Projects → Tasks → Invoices, with dual relations.
- Rollups: total billed, open projects, task count, tasks done.
- Formulas: progress, days overdue, check-in.
- Database views and four inline Home views.
- 46 linked sample rows.
- Start Here, dashboard callouts, and quick links.
- A `template-manifest.json` in the working directory.

**Claude:**

> Build complete. Structural readback:
>
> - 4 databases, 4 dual relations, 4 rollups, 3 formulas.
> - 46 rows: 6 clients, 8 projects, 24 tasks, 8 invoices.
> - Home has 4 inline views; the first is non-empty.
> - Progress calculates on 4 projects; days overdue calculates on 1 invoice.
>
> Build-side QA: **everything testable before handoff passes, 12/14 polish.** Duplicate-link, sales (#30–33), and launch (#34–35) checks are pending until the link, listing, screenshots, and draft product exist. Two polish items: the invoice table has two extra columns, and the Tasks database needs an inline empty-state callout. Neither blocks launch.
>
> **Your turn:** open the page, check the desktop and mobile look, then create the duplicate link:
> 1. Open the root page.
> 2. **Share → Publish** (or **Share to web**).
> 3. Enable **Allow duplicate as template**.
> 4. Copy the link and paste it here.
>
> I can't create that link through the MCP; it's a Notion UI step.

---

## 4. The duplicate-link gate

**You:**

> Looks good on desktop. Mobile Home shows Start Here and This week first. Here's the link: https://www.notion.so/example/Client-OS-abc123

**Claude:**

> Link received. I'll verify it opens and offers **Duplicate** before I use it in a product. I'll also finish the listing copy and a 5-shot screenshot storyboard.
>
> Listing draft is in `listing.md`:
>
> - **Title:** Freelance Client OS — Run Every Client, Project, and Invoice in Notion
> - **Subtitle:** Every client, project, task, and unpaid invoice on one screen — so Friday admin takes 20 minutes, not two hours.
> - **Price:** $39, compare-at $49.
> - **Screenshots:** Home, project board with progress, overdue invoices, Start Here, mobile Home.
>
> Want me to launch it on Pocketsflow?

**You:**

> Yes. Test mode.

---

## 5. Pocketsflow preflight

**Claude:**

> Pocketsflow preflight:
>
> - Mode: **test**.
> - Subdomain: `example-studio`.
> - Currency: USD.
> - Plan: checkout available.
> - Existing product with this name: none.
>
> I'll create a **draft** URL product at $39, with `LAUNCH20` (20%, 7 days). Nothing is public yet.
>
> | Field | Value |
> |---|---|
> | Name | Freelance Client OS |
> | Price | $39 |
> | Compare-at | $49 |
> | Delivery | Notion duplicate link (verified) |
> | Product page | Yes |
> | Published | **draft** |
> | Discount | LAUNCH20, 20%, expires Dec 22 |
>
> Create this as a draft?

**You:**

> Create it.

**Claude:**

> Draft created and verified: `prod_...`, `published: false`, `productType: url`, link attached. Discount `LAUNCH20` created and verified.
>
> Pre-publish QA: **24/24 blockers pass** — duplicate link, listing copy, screenshots, price, and draft status. Manifest is `qa_passed`.
>
> Final publish summary:
>
> - Product page becomes public.
> - Checkout becomes available at $39.
> - LAUNCH20 takes it to $31.20 until Dec 22.
> - Mode is **test**, so no real cards.
>
> Publish? Say **"publish"** and I'll make it live, then create and verify the checkout link.

---

## 6. Publish and checkout

**You:**

> Publish.

**Claude:**

> Published. Checkout created and verified:
>
> - **Product page:** https://example-studio.pocketsflow.com/freelance-client-os
> - **Checkout:** https://checkout.pocketsflow.com/...
> - **Discount:** LAUNCH20 — 20% off, expires Dec 22, 2026 23:59 UTC.
>
> I opened the checkout URL and confirmed it returns a checkout page with the product name and $39 price. Please apply LAUNCH20 in a private window and confirm it drops to $31.20.
>
> **Manual steps:**
> 1. Upload the 5 screenshots in the Pocketsflow product editor. MCP can't upload gallery images.
> 2. Do a test purchase in test mode and confirm the thank-you page delivers the duplicate link.
> 3. Check the product card thumbnail.
>
> Want a launch email draft? If your subscriber list is empty, I'll write a social post instead. I won't send anything without a separate confirmation.

**You:**

> Draft the email.

**Claude:**

> Drafted, not sent:
>
> > **Subject:** The Friday admin ritual, fixed
> >
> > Hey — I built a Notion workspace for freelancers who are tired of chasing invoices and tasks across three apps.
> >
> > It's Client OS. One screen for clients, projects, tasks, and unpaid invoices. Setup takes about 10 minutes.
> >
> > Launch price: $39 (goes to $49 on Dec 22). Code LAUNCH20 for an extra 20% off this week.
> >
> > [See Client OS →](https://example-studio.pocketsflow.com/freelance-client-os)
> >
> > If it's not for you, no worries. If you know a freelancer who needs it, forward this.
>
> Say **"send"** if you want it sent to your subscribers. I'll check the audience count first and confirm the recipient list.

**You:**

> Hold the send. I'll review it.

**Claude:**

> Holding. Manifest updated to `live` with the product ID, checkout URL, and discount. Post-launch checklist is in the repo. When you're ready, the next steps are screenshots, a test purchase, and the first-week launch plan.

---

## What the user got

- A real Notion workspace with 4 linked databases, 46 sample rows, a dashboard, and a Start Here guide.
- A QA report with blockers and polish separated.
- Listing copy, a 5-shot storyboard, a price recommendation, and a launch plan.
- A Pocketsflow draft product, a launch discount, a published product page, and a verified checkout link.
- A manifest that lets them resume in a new session.

## What the skill did not do

- It did not create the Notion duplicate link.
- It did not upload product screenshots.
- It did not send the launch email.
- It did not publish until the user typed "publish."

Those are the honest boundaries. The value is everything between them.
