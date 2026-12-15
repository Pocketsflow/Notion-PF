# Blueprint — Freelance Client OS

> Illustrative worked example. IDs, URLs, and names are placeholders; the structure is the artifact.

## Product

- **Workspace name:** Client OS
- **Listing title:** Freelance Client OS — Run Every Client, Project, and Invoice in Notion
- **Audience:** freelance designers, developers, writers, and consultants with 3–8 active clients
- **Promise:** every client, project, task, and unpaid invoice on one screen — Friday admin in 20 minutes, not two hours
- **Price:** $39 (compare-at $49), launch code `LAUNCH20` for 20% off
- **Aesthetic:** minimal editorial; warm gray cover, mono icons, three semantic colors

## Notion structure

```
Client OS (root)
├── 🏠 Home                     dashboard with inline views
├── 🚀 Start Here               setup, tour, FAQ, support
├── 👥 Clients                  database
├── 📁 Projects                 database
├── ✅ Tasks                    database
└── 🧾 Invoices                 database
```

Four databases, one dashboard, one guide. Deliberately no time tracker, no CRM pipeline, no accounting.

---

## Database: Clients

| Property | Type | Options / config |
|---|---|---|
| Client | title | |
| Company | rich_text | |
| Email | email | |
| Status | select | Lead (gray), Active (green), Paused (yellow), Past (default) |
| Rate | number | dollar |
| Last contact | date | |
| Check-in | formula | 30-day flag |
| Projects | relation | reverse of Projects.Client |
| Invoices | relation | reverse of Invoices.Client |
| Total billed | rollup | Invoices.Amount → sum |
| Open projects | rollup | Projects.Project → count |
| Notes | rich_text | |

**Formula — Check-in**

```
if(empty(prop("Last contact")), "No contact",
  if(dateBetween(prop("Last contact"), now(), "days") > 30, "Check in", "OK"))
```

**Why it earns its place:** the dashboard can surface clients who have gone quiet, which is the most common way freelancers lose repeat work.

---

## Database: Projects

| Property | Type | Options / config |
|---|---|---|
| Project | title | |
| Client | relation | → Clients, dual, reverse "Projects" |
| Status | select | Not started (gray), In progress (blue), In review (yellow), Delivered (green) |
| Type | select | Design, Build, Retainer, One-off |
| Start | date | |
| Due | date | |
| Budget | number | dollar |
| Hours | number | number |
| Task count | rollup | Tasks.Task → count |
| Tasks done | rollup | Tasks.Done → checked |
| Progress | formula | percent |
| Tasks | relation | reverse of Tasks.Project |
| Invoices | relation | reverse of Invoices.Project |

**Formula — Progress**

```
if(prop("Task count") == 0, 0, prop("Tasks done") / prop("Task count"))
```

Format as percent. Guard the zero case; an empty project must show 0%, not an error.

---

## Database: Tasks

| Property | Type | Options / config |
|---|---|---|
| Task | title | |
| Project | relation | → Projects, dual, reverse "Tasks" |
| Status | select | To do (gray), Doing (blue), Done (green) |
| Priority | select | High (red), Medium (yellow), Low (gray) |
| Due | date | |
| Estimate | number | number, minutes |
| Done | checkbox | drives the progress rollup |

**Why a checkbox and a status?** The checkbox is a fast binary for the progress rollup; the status gives the board three columns. The Start Here page explains the relationship so it does not feel redundant.

---

## Database: Invoices

| Property | Type | Options / config |
|---|---|---|
| Invoice | title | `INV-014 — Acme` |
| Client | relation | → Clients, dual, reverse "Invoices" |
| Project | relation | → Projects, dual, reverse "Invoices" |
| Amount | number | dollar |
| Status | select | Draft (gray), Sent (blue), Paid (green), Overdue (red) |
| Issued | date | |
| Due | date | |
| Paid on | date | |
| Days overdue | formula | number |
| File | url | link to the PDF |

**Formula — Days overdue**

```
if(prop("Status") == "Paid", 0, max(0, dateBetween(prop("Due"), now(), "days")))
```

**Why the formula instead of a status-only view?** It answers "how late?" not just "is it late?" — the number a freelancer actually chases.

---

## Relations map

```
Clients 1 ─── n Projects
Clients 1 ─── n Invoices
Projects 1 ── n Tasks
Projects 1 ── n Invoices
```

All four are dual properties so a client page shows its projects and invoices, and a project page shows its tasks and invoices.

---

## Views

### Home (inline, in order)

1. **This week** — Tasks; filter `Done is unchecked` and `Due is on or before +7 days`; sort `Due ascending`; list. Shows the immediate work.
2. **Active projects** — Projects; filter `Status is not Delivered`; board grouped by `Status`; card shows `Client`, `Due`, `Progress`.
3. **Unpaid invoices** — Invoices; filter `Status is Sent or Overdue`; table with `Invoice`, `Client`, `Amount`, `Due`, `Days overdue`; sort `Days overdue descending`.
4. **Clients to check in** — Clients; filter `Check-in is "Check in"`; table with `Client`, `Last contact`, `Total billed`.

Plus: a Start Here callout at the top, a Friday review callout at the bottom, and quick links.

### Database views

**Clients**
- `Clients — table`: Client, Status, Rate, Total billed, Last contact.
- `Clients — board`: grouped by Status.

**Projects**
- `Projects — board`: grouped by Status; card shows Client, Due, Progress.
- `Projects — timeline`: Start → Due; color by Status.
- `Projects — table`: Project, Client, Status, Due, Budget, Progress.

**Tasks**
- `Tasks — today`: filter Due is today, Done unchecked; sort Priority.
- `Tasks — this week`: filter Due within 7 days, Done unchecked; board by Priority.
- `All tasks`: table with Project, Status, Priority, Due, Estimate.

**Invoices**
- `Invoices — table`: Invoice, Client, Status, Amount, Due, Days overdue; sort Days overdue descending.
- `Invoices — board`: grouped by Status.
- `Invoices — calendar`: by Due date; filter Status is not Paid.

---

## Dashboard copy

**Start Here callout**

> 🚀 **Start here** — Read the 3-step setup, then delete the sample rows. It takes 10 minutes.

**Friday review callout**

> 🗓️ **Friday review (20 min)** — 1) Mark done tasks. 2) Send overdue invoices. 3) Check in on any client with no contact in 30 days. 4) Pick next week's three priorities.

**Quick links**

> Clients · Projects · Tasks · Invoices · Start Here

---

## Sample data

| Database | Rows | Mix |
|---|---|---|
| Clients | 6 | 3 Active, 1 Lead, 1 Paused, 1 Past |
| Projects | 8 | 4 In progress, 2 Delivered, 1 In review, 1 Not started |
| Tasks | 24 | 6 Done, 5 overdue, 8 this week, 5 later |
| Invoices | 8 | 3 Paid, 2 Sent, 1 Overdue, 2 Draft |

**Narrative:** a freelance brand designer with six clients, two retainers, one late invoice, and a project delivering this week. Dates are relative to the build date so the dashboard is alive on day one.

**Names:** realistic but fictional (Acme Studio, Northline Coffee, Harbor & Co.). No real client data.

---

## Start Here outline

1. Welcome — what this is, the 10-minute promise.
2. Setup — duplicate, read, delete sample rows, add first client, add first project, add first task.
3. Tour — one sentence per database.
4. The Friday review — the habit that makes it work.
5. Make it yours — rename, hide, add properties; what not to delete.
6. FAQ — paid plan, team sharing, mobile, updates, support.
7. Version + support contact.

---

## Out of scope (deliberate)

- Time tracking (use your existing timer; log hours in Projects).
- Accounting, tax, or payment processing.
- A sales CRM pipeline (this is for active clients, not leads).
- Per-database "New page" templates and button automations (manual Notion steps; the template works without them).
- A public client portal (a future upsell).

---

## Build order

1. Root page with title, icon, cover, Start Here placeholder.
2. Clients → Projects → Tasks → Invoices, with relations and computed properties.
3. Database views.
4. Sample rows in dependency order.
5. Inline Home views.
6. Start Here page; replace the placeholder link.
7. Dashboard callouts and quick links.
8. Structural readback; QA; screenshots; duplicate link.

---

## QA focus for this build

- Progress shows 0% for a project with no tasks.
- Days overdue is 0 for paid and future invoices.
- The unpaid invoices view excludes drafts.
- A client page shows the right projects and invoices.
- The Friday review callout is visible without scrolling on desktop.
- Mobile Home shows the Start Here callout and This week list first.
