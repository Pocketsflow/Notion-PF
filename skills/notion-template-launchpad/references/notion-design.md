# Notion design: make it look and feel like a product

A Notion template is judged in the first 10 seconds: the cover, the dashboard, and whether the data looks real. Design is not decoration; it is how the buyer understands the system.

---

## 1. The first-screen test

When the buyer opens the duplicate, they should be able to answer:

1. **What is this?** — title, icon, one-line promise.
2. **Where do I start?** — a visible Start Here callout or button.
3. **What needs attention?** — one dashboard view that is not empty.
4. **What is the vibe?** — a coherent visual system, not a pile of emojis.

If any answer is missing, fix it before adding another database.

---

## 2. Visual system

Pick one lane and stay in it. Mixing styles reads as amateur.

| Lane | Icons | Covers | Type | Best for |
|---|---|---|---|---|
| **Minimal editorial** | 1–2 monochrome emoji or none | Soft neutral gradient or photo | Sentence case, lots of whitespace | Consultants, designers, premium |
| **Warm personal** | Earth-tone emoji (🌿 ☕️ 🧺) | Linen, paper, sunlight photos | Rounded, friendly | Students, wellness, personal finance |
| **Bold studio** | High-contrast emoji (⚡️ 🎯 🔥) | Abstract gradient, dark | Strong headings, fewer colors | Creators, agencies, tech |
| **Corporate clean** | Simple line icons via images | Blue/gray gradient | Neutral, scannable | B2B, ops, finance |

**Rules**

- **One icon per page**, matching the lane. Do not use five different icon styles.
- **One cover for the root page**; child databases do not need covers. Too many covers slows the page and looks noisy.
- **Three to five colors maximum**, used semantically (red = overdue, amber = waiting, green = done). Do not rely on color alone; pair it with a label.
- **Sentence case** for headings and properties. Avoid ALL CAPS except tiny labels.
- **No emoji in every property name.** It becomes visual noise.

### Covers

Use one of these, in order of preference:

1. A brand asset supplied by the user (best; stable URL).
2. A Notion built-in cover chosen by the user from the page's cover gallery.
3. A stable stock image URL the user approves (Unsplash/Pexels direct image URL).

Do **not** hotlink a random image search result or a URL you have not verified. A broken cover is worse than no cover. If no reliable URL exists, skip the cover rather than ship a broken one.

### Icons

Use emoji for speed and consistency. Keep a small set:

- Home 🏠 · Clients 👥 · Projects 📁 · Tasks ✅ · Invoices 🧾
- Content 🎬 · Ideas 💡 · Assets 🖼️ · Sponsors 🤝
- Courses 📚 · Assignments 📝 · Exams 🧪 · Readings 📖
- Applications 📨 · Companies 🏢 · Contacts 👤 · Interviews 🗓️
- Accounts 🏦 · Transactions 💳 · Budgets 📊 · Goals 🎯
- Deals 💼 · Deliverables 📦 · Start Here 🚀

If the user has a brand icon, use an image URL instead of an emoji for the root page only.

---

## 3. Dashboard wireframe

The Home page is a **decision surface**, not a museum. Aim for one screen, two columns where supported, and no more than four sections.

```
┌──────────────────────────────────────────────────────────────┐
│  ICON  Template Name                                         │
│  One-line promise                                            │
│                                                              │
│  ┌─ Start here ──────────────┐  ┌─ This week ─────────────┐ │
│  │ 1. Read the 3-step setup  │  │ • Task due today        │ │
│  │ 2. Delete the sample data │  │ • Task due tomorrow     │ │
│  │ 3. Add your first row     │  │ • Overdue invoice       │ │
│  └───────────────────────────┘  └─────────────────────────┘ │
│                                                              │
│  ┌─ Active work ───────────────────────────────────────────┐ │
│  │  [Board: projects by status]                           │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Money / proof ───────────┐  ┌─ Quick links ───────────┐ │
│  │  Unpaid invoices table    │  │  Clients · Projects ·   │ │
│  │  Total billed callout     │  │  Invoices · Start Here  │ │
│  └───────────────────────────┘  └─────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

**Section order**

1. **Start Here** — the first action. A callout, not a paragraph.
2. **This week** — the most time-sensitive view.
3. **Active work** — a board or table that shows the system's depth.
4. **Proof** — a number or money view that demonstrates the payoff.
5. **Quick links** — only if navigation is not obvious.

If columns are not supported by the MCP content format, stack the sections in that order. Do not fake a two-column layout with tables.

---

## 4. Start Here page

This page is the difference between a template and a pile of databases. Keep it under one screen.

```
🚀 Start Here

Welcome. This takes 10 minutes.

1. Read this page (2 min)
2. Open each database and delete the sample rows (3 min)
3. Add your first real client/project/task (3 min)
4. Set your weekly review day (1 min)
5. Make it yours: rename views, change colors, add properties (1 min)

What's inside
- Clients: ...
- Projects: ...
- Tasks: ...
- Invoices: ...

How to use it
- Add a client before a project.
- Add a project before a task.
- Create invoices from the project page.

FAQ
- Can I delete a database? Yes, if you don't need it.
- Can I share this with my team? Yes, one workspace.
- Does it work on mobile? Yes; the Home page is designed for it.

Need help? [support email]
```

**Rules**

- Number the steps. "Set up" is not a step; "add your first client" is.
- Tell the buyer to delete the sample data. Do not make them guess.
- Include one sentence per database, not a feature list.
- Put the FAQ here, not in a separate page that nobody opens.
- Link back to Home.

---

## 5. Database views

Views are the product. A database with one ugly table feels like a spreadsheet; three well-named views feel like software.

### View selection

| Job | View | Settings |
|---|---|---|
| **What do I do next?** | List or board | Filter to not done, sort by due/priority, group by status |
| **What is the pipeline?** | Board | Group by stage; show a key property on the card |
| **When is it happening?** | Calendar or timeline | Date property; color by category |
| **What does the collection look like?** | Gallery | Cover image or icon; 3 properties max |
| **What is the full record?** | Table | 6–8 columns max; freeze the name column |
| **What is the trend?** | Chart (if available) | One measure, one dimension; do not overbuild |

### View naming

Name the view as the question it answers:

- "This week" · "Today" · "Waiting on client" · "Unpaid" · "Next exams" · "Idea shortlist"

Never ship "View 1," "Table," or "Board view."

### View hygiene

- **Max 6–8 visible properties** in a table. Hide the rest.
- **One filter stack**, not five conflicting filters. If a view is empty, the filter is the first suspect.
- **Sort by the thing that creates urgency** (due date, score, amount), not by created time.
- **Group boards by a property with 3–6 options.** More than that becomes a hallway.
- **Use conditional colors** for status/priority if available; keep them semantic.
- **Put the primary view on the database page**, and inline the 2–4 most useful views on Home.

### Database page layout

Read `notion://docs/database-page-layouts` before changing a database's page layout. A good record page shows:

1. Cover or icon (optional).
2. Title and the 4–6 properties that matter.
3. A short "how to use this record" callout.
4. Related views (tasks for a project, invoices for a client).
5. Notes or content.

Do not dump 20 properties above the fold. The record page should feel like a document, not a form.

---

## 6. Content blocks

Use Notion blocks with intent:

- **Callout** — instructions, warnings, the one thing to read. One icon, one color, short text.
- **Toggle** — long explanations, FAQ, archive. Closed by default.
- **Divider** — between dashboard sections; sparingly.
- **Quote** — the promise or a testimonial; not for instructions.
- **Columns** — two or three at most; collapse to stacked on mobile.
- **Linked page** — navigation to a database or Start Here.

**Callout patterns**

> 💡 **How this works** — Add a client first, then a project, then tasks. Invoices can link to either.

> ⚠️ **Before you start** — Delete the sample rows. They are there to show the system, not to be your data.

> ✅ **Weekly review** — Every Friday: clear tasks, send invoices, pick next week's three priorities.

Keep callouts under 25 words. If it needs more, use a toggle.

---

## 7. Sample data that sells

Sample data is a demo, a tutorial, and a proof of depth. It must look like a real month.

**Do**

- Use realistic names, companies, projects, and amounts.
- Use dates relative to today: some overdue, some this week, some next month.
- Cover every status at least once (including done and overdue).
- Link rows correctly so rollups show real numbers.
- Include one "hero" row that makes the dashboard look good.

**Don't**

- Use `Item 1`, `Test`, `Lorem ipsum`, or `John Doe`.
- Fill every row with the same status.
- Leave relations empty; broken rollups are worse than no rollups.
- Use fake revenue numbers that imply the buyer will make money.

**Counts:** 8–12 rows per database is enough to feel alive without overwhelming. For a premium template, 12–20 in the main database.

---

## 8. Mobile

Most buyers will check the template on a phone before using it on desktop. Design for one column.

- Home: Start Here callout, then a list view of this week's items. Avoid wide tables above the fold.
- Boards: group by a small set of stages; cards with 2 properties max.
- Tables: hide everything except name, status, and date.
- Covers: keep them short (a tall cover eats the first screen).
- Test on the Notion mobile app, not just a narrow browser window.

If a view is unusable on mobile, add a mobile-friendly alternate view (list or gallery) and link it from Home.

---

## 9. Empty states

Every database should explain itself when it is empty.

- A callout at the top: "What this database is for" + "Add your first row" + one example.
- A sample row that the buyer can duplicate or delete.
- A view that is never empty: "All [items]" with no filter.

When the buyer deletes the sample data, the empty state should still teach. Do not rely on sample rows alone.

---

## 10. Accessibility and polish

- **Contrast:** test text on colored callouts and covers in both light and dark mode.
- **Color plus label:** "Overdue" text, not just a red dot.
- **Tap targets:** keep links and buttons large enough on mobile.
- **No flashing or animated covers.** They distract and date the product.
- **Consistent capitalization** in select options: pick "In progress" everywhere, not "In Progress" in one database and "in-progress" in another.
- **No dead links.** Check every URL and linked page before shipping.

---

## 11. The design QA pass

Before you call it polished:

1. Open the root page at desktop width. Does it pass the first-screen test?
2. Open it on mobile. Is the first action visible without scrolling?
3. Open every database. Is the primary view non-empty and correctly filtered?
4. Open a record page. Are the properties readable, not overwhelming?
5. Check the Start Here steps against the actual template. Do they match?
6. Check every cover, icon, and link. Any broken?
7. Ask a human: "Would you pay for this?" If the answer is "maybe," the design is not done.

Visual judgment is human. The skill can verify structure; the user must confirm the look.
