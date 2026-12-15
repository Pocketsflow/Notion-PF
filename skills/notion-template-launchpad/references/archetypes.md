# Archetypes: proven Notion template structures

An archetype is a starting schema, not a straitjacket. Pick the one closest to the buyer's job, then cut anything that does not serve the promise.

> **If a `database-designer` skill is installed,** defer property-level design questions to it. This file owns the product shape: what the buyer gets, how it connects, and what makes it worth paying for.

## Chooser

| Archetype | Buyer | Core job | Databases | Price band |
|---|---|---|---|---|
| **Freelance Client OS** | Freelance designer, developer, writer, consultant | See clients, projects, tasks, and unpaid invoices in one place | 4 | $29–39 |
| **Content Creator OS** | Solo creator, newsletter writer, YouTuber | Turn ideas into published content and sponsor deals | 4 | $19–39 |
| **Student Semester OS** | University student | Know what is due, what it is worth, and what to study next | 4 | $9–19 |
| **Job Search CRM** | Job seeker, career switcher | Run a pipeline of applications, contacts, and interviews | 4 | $15–29 |
| **Personal Finance Dashboard** | Budget-conscious professional | See balances, spending, budgets, and goals without a spreadsheet | 4 | $19–39 |
| **Solopreneur CRM** | Solo consultant or small agency | Run deals, clients, projects, deliverables, and invoices | 5 | $49–99 |

**v1 recommendation:** build Freelance Client OS, Content Creator OS, or Student Semester OS first. They are easy to demo and have clear, recurring jobs. The other three are strong second products or premium upgrades.

**Property-type note:** use `select` for pipeline stages unless your MCP version supports `status` groups cleanly. Boards work the same, and `select` avoids schema surprises. Use `status` only if you can verify the groups after creation.

---

## 1. Freelance Client OS

**Promise:** "Every client, project, task, and unpaid invoice on one screen — so Friday admin takes 20 minutes, not two hours."

**Buyer:** a freelancer juggling 3–8 active clients. They currently use a spreadsheet for invoices, a task app for work, and memory for everything else.

**Pages:** `🏠 Home` · `👥 Clients` · `📁 Projects` · `✅ Tasks` · `🧾 Invoices` · `📖 Start Here`

### Databases

**Clients**
| Property | Type | Notes |
|---|---|---|
| Client | title | Person or company |
| Company | rich_text | |
| Email | email | |
| Status | select | Lead, Active, Paused, Past |
| Rate | number | Hourly or project rate; currency format |
| Last contact | date | Powers the check-in flag |
| Portal / notes | url, rich_text | Links to Drive, contracts, etc. |

**Projects**
| Property | Type | Notes |
|---|---|---|
| Project | title | Outcome-shaped name, e.g. "Spring brand refresh" |
| Client | relation → Clients | Two-way; show on Clients |
| Status | select | Not started, In progress, In review, Delivered |
| Type | select | Design, Build, Retainer, One-off |
| Start / Due | date | Timeline view |
| Budget | number | Currency |
| Hours | number | Actual or estimated |
| Progress | formula | From task rollups (below) |

**Tasks**
| Property | Type | Notes |
|---|---|---|
| Task | title | Verb-first, e.g. "Send homepage draft" |
| Project | relation → Projects | Two-way |
| Status | select | To do, Doing, Done |
| Priority | select | High, Medium, Low |
| Due | date | |
| Estimate | number | Minutes |
| Done | checkbox | Used by the progress rollup |

**Invoices**
| Property | Type | Notes |
|---|---|---|
| Invoice | title | `INV-014 — Acme` |
| Client | relation → Clients | Two-way |
| Project | relation → Projects | Optional |
| Amount | number | Currency |
| Status | select | Draft, Sent, Paid, Overdue |
| Issued / Due / Paid on | date | |
| Days overdue | formula | See below |
| File | files & media or url | PDF link |

### Relations and rollups

- Projects → Clients; Tasks → Projects; Invoices → Clients and Projects.
- Clients: **Total billed** = rollup of Invoices → Amount → Sum.
- Clients: **Open projects** = rollup of Projects → Status → Count (rename it clearly; it counts all projects, not only open ones).
- Projects: **Task count** = rollup of Tasks → Task → Count.
- Projects: **Tasks done** = rollup of Tasks → Done → Checked.
- Projects: **Progress** = formula: `if(prop("Task count") == 0, 0, prop("Tasks done") / prop("Task count"))`, formatted as percent.

### Formulas

- Invoice **Days overdue**: `if(prop("Status") == "Paid", 0, max(0, dateBetween(prop("Due"), now(), "days")))`
- Client **Check-in**: `if(empty(prop("Last contact")), "No contact", if(dateBetween(prop("Last contact"), now(), "days") > 30, "Check in", "OK"))`
- Project **Budget used**: `if(prop("Budget") == 0, 0, prop("Hours") * prop("Client rate") / prop("Budget"))` only if you add a rate rollup; otherwise skip this and keep the template simpler.

### Views

**Home (inline):**
1. **This week** — Tasks, filtered to `Done is unchecked` and `Due is within the next 7 days`, sorted by Due. List.
2. **Active projects** — Projects, filtered to `Status is not Delivered`, board grouped by Status.
3. **Unpaid invoices** — Invoices, filtered to `Status is Sent or Overdue`, table with Amount, Due, Days overdue.
4. **Clients to check in** — Clients, filtered to `Check-in is Check in`, table.

**Clients:** table (Client, Status, Rate, Total billed, Last contact); board by Status.
**Projects:** board by Status; timeline by Start/Due; table with Client, Due, Progress.
**Tasks:** "Today" list (Due is today, not Done); "This week" board by Priority; "All tasks" table.
**Invoices:** table with Status, Amount, Due, Days overdue; board by Status; calendar by Due.

### Sample data

6 clients (mix of active, lead, past), 8 projects (2 delivered, 4 active, 2 not started), 24 tasks (some overdue, some done), 8 invoices (2 paid, 3 sent, 1 overdue, 2 draft). Dates relative to today so the dashboard looks alive.

### Differentiator

A **Friday review** callout on Home: "1) Mark done tasks. 2) Send overdue invoices. 3) Check in on any client with no contact in 30 days. 4) Pick next week's three priorities." This turns four databases into a 20-minute ritual.

### QA focus

- Progress rollup shows 0% when there are no tasks, not an error.
- Overdue formula returns 0 for paid invoices.
- Unpaid invoices view does not show drafts.
- Relation pages link both ways; opening a client shows their projects and invoices.

---

## 2. Content Creator OS

**Promise:** "Never open a blank page on publish day: ideas, scripts, assets, and sponsor deadlines in one pipeline."

**Buyer:** a solo creator publishing 2–5 times a week across YouTube, a newsletter, and social. They have notes in five places and sponsor deliverables in email.

**Pages:** `🏠 Home` · `🎬 Pipeline` · `💡 Ideas` · `🖼️ Assets` · `🤝 Sponsors` · `📖 Start Here`

### Databases

**Content**
| Property | Type | Notes |
|---|---|---|
| Title | title | Working title |
| Status | select | Idea, Scripting, Filming, Editing, Scheduled, Published |
| Platform | multi_select | YouTube, Instagram, TikTok, LinkedIn, Newsletter |
| Publish date | date | Calendar view |
| Hook | rich_text | The first line; useful in the table |
| Format | select | Video, Short, Post, Newsletter, Podcast |
| Published URL | url | |
| Views | number | Optional; post-publish tracking |

**Ideas**
| Property | Type | Notes |
|---|---|---|
| Idea | title | |
| Status | select | Inbox, Shortlisted, Used, Parked |
| Score | number | 1–5 |
| Source | rich_text | Comment, DM, book, shower thought |
| Tags | multi_select | |
| Content | relation → Content | What it became |

**Assets**
| Property | Type | Notes |
|---|---|---|
| Asset | title | |
| Type | select | Thumbnail, B-roll, Graphic, Audio, Doc |
| Content | relation → Content | |
| Status | select | Needed, In progress, Ready |
| File | files & media or url | |

**Sponsors**
| Property | Type | Notes |
|---|---|---|
| Sponsor | title | |
| Contact | rich_text / email | |
| Status | select | Prospecting, Pitched, Negotiating, Signed, Delivered, Paid |
| Deal value | number | Currency |
| Deliverables | rich_text | |
| Due | date | |
| Content | relation → Content | The sponsored piece |

### Relations and rollups

- Content ↔ Ideas; Assets → Content; Sponsors ↔ Content.
- Content: **Asset count** = rollup of Assets → Asset → Count.
- Ideas: **Used in** = rollup of Content → Title → Count.
- Sponsors: **Pieces** = rollup of Content → Title → Count; **Total views** = rollup of Content → Views → Sum (if you track views).

### Formulas

- Content **Days until publish**: `if(empty(prop("Publish date")), "", dateBetween(now(), prop("Publish date"), "days"))`
- Content **Publish label**: `if(empty(prop("Publish date")), "Unscheduled", formatDate(prop("Publish date"), "MMM D"))`
- Ideas **Priority label**: `if(prop("Score") >= 4, "🔥 Make next", if(prop("Score") >= 3, "Shortlist", "Park"))`

### Views

**Home (inline):**
1. **This week's publishing** — Content, filtered to Publish date is within the next 7 days, calendar or list.
2. **In production** — Content, filtered to Status is Scripting, Filming, or Editing, board by Status.
3. **Sponsor deadlines** — Sponsors, filtered to Status is Signed or Delivered, table with Due and Deal value.
4. **Idea shortlist** — Ideas, filtered to Score ≥ 3 and Status is not Used/Parked, table sorted by Score.

**Pipeline:** board by Status; calendar by Publish date; table by Platform.
**Ideas:** board by Status; table sorted by Score.
**Assets:** gallery with Type; table filtered to Needed.
**Sponsors:** board by Status; table with Deal value and Due.

### Sample data

12 content items across stages (2 published, 3 scheduled, 4 in production, 3 ideas), 10 ideas with mixed scores, 8 assets, 3 sponsors (one signed, one pitched, one paid). Include realistic hooks, not "Lorem ipsum."

### Differentiator

A **repurposing row** on each content page: "1 long-form → 1 short → 1 newsletter → 1 carousel." This makes the system about output volume, not just storage.

### QA focus

- Calendar view uses Publish date, not created date.
- Sponsor deadlines appear before they are overdue.
- Assets gallery is not empty and links back to content.
- Scoring formula does not break when Score is empty.

---

## 3. Student Semester OS

**Promise:** "Open one page and know what is due, how much it counts, and what to study next — for the whole semester."

**Buyer:** a university student taking 4–6 courses, juggling syllabi, readings, and exam dates. They currently use a paper planner plus the LMS calendar.

**Pages:** `🏠 Home` · `📚 Courses` · `📝 Assignments` · `🧪 Exams` · `📖 Readings` · `📖 Start Here`

### Databases

**Courses**
| Property | Type | Notes |
|---|---|---|
| Course | title | e.g. "Intro to Microeconomics" |
| Code | rich_text | ECON 101 |
| Instructor | rich_text | |
| Schedule | rich_text | Mon/Wed 10:00 |
| Credits | number | |
| Grade | number | Current or target |
| Color | select | For calendar scanning |

**Assignments**
| Property | Type | Notes |
|---|---|---|
| Assignment | title | |
| Course | relation → Courses | Two-way |
| Type | select | Homework, Essay, Project, Quiz, Lab |
| Due | date | |
| Status | select | Not started, In progress, Submitted, Graded |
| Weight | number | Percent of course grade |
| Score | number | 0–100 |
| Notes | rich_text | |

**Exams**
| Property | Type | Notes |
|---|---|---|
| Exam | title | |
| Course | relation → Courses | Two-way |
| Date | date | |
| Weight | number | Percent |
| Score | number | |
| Study status | select | Not started, Reviewing, Ready |
| Location | rich_text | |

**Readings**
| Property | Type | Notes |
|---|---|---|
| Reading | title | |
| Course | relation → Courses | Two-way |
| Type | select | Textbook, Article, Paper |
| Due | date | |
| Status | select | Unread, Reading, Done |
| Pages | number | |
| Link | url | |

### Relations and rollups

- Assignments, Exams, Readings → Courses.
- Courses: **Assignments** = rollup count; **Exams** = rollup count; **Readings** = rollup count.
- Courses: **Weighted points** = rollup of Assignments → a formula property `Weighted points` → Sum; **Weight graded** = rollup of Assignments → a formula `Graded weight` → Sum.
- Assignments: **Weighted points** = `if(empty(prop("Score")), 0, prop("Score") * prop("Weight") / 100)`.
- Assignments: **Graded weight** = `if(empty(prop("Score")), 0, prop("Weight"))`.
- Course **Current grade** = `if(prop("Weight graded") == 0, "—", round(prop("Weighted points") / prop("Weight graded") * 100) / 100)`; format as percent.

> This is the one place a formula chain is worth the complexity. Test it with two graded assignments before shipping.

### Formulas

- Assignment **Days until due**: `if(empty(prop("Due")), "", dateBetween(now(), prop("Due"), "days"))`
- Exam **Days until exam**: same pattern with Date.
- Reading **Progress label**: `if(prop("Status") == "Done", "✓", if(prop("Status") == "Reading", "Reading", "Unread"))`

### Views

**Home (inline):**
1. **Due this week** — Assignments, filtered to Due within 7 days and Status not Submitted/Graded, table sorted by Due.
2. **Next exams** — Exams, filtered to Date is on or after today, table sorted by Date.
3. **Course load** — Courses, gallery with Credits and Current grade.
4. **Reading queue** — Readings, filtered to Status is not Done, table sorted by Due.

**Courses:** gallery with Color; table with Credits, Assignments, Exams, Current grade.
**Assignments:** calendar by Due; board by Status; table grouped by Course.
**Exams:** calendar by Date; table with Study status.
**Readings:** board by Status; table grouped by Course.

### Sample data

5 courses, 10 assignments (2 graded, 3 submitted, 5 upcoming), 4 exams, 8 readings. Use a realistic semester calendar with dates relative to today.

### Differentiator

A **Sunday reset** callout: "1) Check the week's deadlines. 2) Move one reading to Done. 3) Pick the next exam and set Study status to Reviewing. 4) Update any score." It teaches the habit, not just the schema.

### QA focus

- Current grade shows "—" when nothing is graded, not `NaN`.
- Calendar views show the correct dates.
- Course gallery colors are distinct and readable in light and dark mode.
- A new assignment with no score does not distort the grade.

---

## 4. Job Search CRM

**Promise:** "Run your job search like a pipeline: every application, contact, and interview in one place, with the next step always visible."

**Buyer:** a job seeker or career switcher sending 5–15 applications a week. They currently use a spreadsheet and lose track of follow-ups.

**Pages:** `🏠 Home` · `📨 Applications` · `🏢 Companies` · `👤 Contacts` · `🗓️ Interviews` · `📖 Start Here`

### Databases

**Applications**
| Property | Type | Notes |
|---|---|---|
| Role | title | |
| Company | relation → Companies | Two-way |
| Status | select | Saved, Applied, Screen, Interview, Offer, Rejected, Withdrawn |
| Applied | date | |
| Source | select | Referral, LinkedIn, Job board, Cold outreach, Other |
| Salary range | rich_text | |
| JD link | url | |
| Next step | rich_text | |
| Next step date | date | Powers follow-up views |

**Companies**
| Property | Type | Notes |
|---|---|---|
| Company | title | |
| Industry | select | |
| Size | select | 1–10, 11–50, 51–200, 201–1000, 1000+ |
| Website | url | |
| Status | select | Target, Applied, Interviewing, Closed |

**Contacts**
| Property | Type | Notes |
|---|---|---|
| Name | title | |
| Company | relation → Companies | Two-way |
| Role | rich_text | |
| Email | email | |
| LinkedIn | url | |
| Last contact | date | |
| Next follow-up | date | |

**Interviews**
| Property | Type | Notes |
|---|---|---|
| Interview | title | e.g. "Hiring manager — round 2" |
| Application | relation → Applications | Two-way |
| Date | date | |
| Type | select | Recruiter, Hiring manager, Panel, Take-home, Final |
| Status | select | Scheduled, Completed, Cancelled |
| Prep done | checkbox | |
| Notes | rich_text | |

### Relations and rollups

- Applications → Companies; Contacts → Companies; Interviews → Applications.
- Companies: **Applications** = rollup count; **Contacts** = rollup count.
- Applications: **Interviews** = rollup count; **Company status** = rollup of Company → Status (optional).
- Applications: **Days since applied** = formula (below).

### Formulas

- Application **Days since applied**: `if(empty(prop("Applied")), "", dateBetween(prop("Applied"), now(), "days"))`
- Application **Follow-up flag**: `if(empty(prop("Next step date")), "No next step", if(prop("Next step date") < now(), "Overdue", "On track"))`
- Contact **Follow-up flag**: same pattern with Next follow-up.
- Application **Stage age**: `if(empty(prop("Applied")), "", if(prop("Status") == "Applied" and dateBetween(prop("Applied"), now(), "days") > 10, "Chase", "OK"))`

### Views

**Home (inline):**
1. **Pipeline** — Applications, board by Status.
2. **Follow-ups due** — Applications, filtered to Next step date is on or before today and Status is not Rejected/Withdrawn, table.
3. **This week's interviews** — Interviews, filtered to Date within 7 days, table.
4. **Weekly target** — a callout with the user's target (e.g., 5 applications, 3 follow-ups) and a checklist.

**Applications:** board by Status; table with Company, Applied, Days since, Next step; calendar by Next step date.
**Companies:** gallery or table with Applications and Contacts counts.
**Contacts:** table sorted by Next follow-up.
**Interviews:** calendar by Date; table with Prep done.

### Sample data

12 applications across stages, 8 companies, 6 contacts, 4 interviews. Include one overdue follow-up and one offer-stage application so the dashboard demonstrates the range.

### Differentiator

A **weekly review** callout: "1) Move stale applications. 2) Send the follow-ups that are due. 3) Add one new target company. 4) Prep the next interview." It turns a static tracker into a search operating rhythm.

### QA focus

- Follow-up flag does not fire for rejected or withdrawn applications (add the filter in the view).
- Interview dates appear in the calendar.
- Company rollups count only linked rows.
- Empty "Next step date" does not show "Overdue."

---

## 5. Personal Finance Dashboard

**Promise:** "See what you have, what you spent, and what is left — without maintaining a spreadsheet."

**Buyer:** a budget-conscious professional who wants a simple monthly system, not full accounting. They currently use a spreadsheet or a banking app.

**Pages:** `🏠 Home` · `🏦 Accounts` · `💳 Transactions` · `📊 Budgets` · `🎯 Goals` · `📖 Start Here`

### Databases

**Accounts**
| Property | Type | Notes |
|---|---|---|
| Account | title | |
| Type | select | Checking, Savings, Credit, Investment, Cash |
| Institution | rich_text | |
| Balance | number | Manual or last reconciled |
| Currency | select | |
| Active | checkbox | Hide closed accounts from views |

**Transactions**
| Property | Type | Notes |
|---|---|---|
| Transaction | title | Merchant or description |
| Date | date | |
| Amount | number | Use positive numbers; the Type property carries direction |
| Type | select | Income, Expense, Transfer |
| Category | select | Housing, Food, Transport, Health, Fun, Bills, Savings, Other |
| Account | relation → Accounts | Two-way |
| Budget | relation → Budgets | Links to the month's budget row |
| Reviewed | checkbox | |

**Budgets**
| Property | Type | Notes |
|---|---|---|
| Budget | title | e.g. "Food — Dec 2026" |
| Category | select | Same options as Transactions |
| Month | date | First of the month |
| Budget | number | Planned amount |
| Spent | rollup | From Transactions → Amount → Sum |
| Remaining | formula | Budget minus Spent |
| % used | formula | Spent divided by Budget |

**Goals**
| Property | Type | Notes |
|---|---|---|
| Goal | title | e.g. "Emergency fund" |
| Target | number | |
| Saved | number | Manual, or rollup from a savings account |
| Target date | date | |
| Status | select | Active, Paused, Done |
| Account | relation → Accounts | Optional |

### Relations and rollups

- Transactions → Accounts; Transactions → Budgets; Goals → Accounts.
- Budgets: **Spent** = rollup of Transactions → Amount → Sum.
- Accounts: **Transactions** = rollup count (optional; can clutter).
- Goals: **Progress** = formula `if(prop("Target") == 0, 0, prop("Saved") / prop("Target"))`.

### Formulas

- Budget **Remaining**: `prop("Budget") - prop("Spent")`
- Budget **% used**: `if(prop("Budget") == 0, 0, prop("Spent") / prop("Budget"))`
- Transaction **Month**: `formatDate(prop("Date"), "MMM YYYY")`
- Goal **Status label**: `if(prop("Saved") >= prop("Target"), "🎉 Funded", if(prop("Target date") < now(), "Past due", "On track"))`

### Views

**Home (inline):**
1. **This month** — Transactions, filtered to Month is the current month, table with Date, Amount, Category, Account.
2. **Budget health** — Budgets, filtered to Month is the current month, table with Budget, Spent, Remaining, % used.
3. **Accounts** — Accounts, filtered to Active, table with Type and Balance.
4. **Goals** — Goals, gallery with Progress.

**Transactions:** table by Date; board by Category; calendar by Date.
**Budgets:** table grouped by Month; board by Category.
**Goals:** gallery; table with Target date.

### Sample data

4 accounts (checking, savings, credit, investment), 20 transactions across 3 categories, 6 budget rows for the current month, 3 goals. Keep amounts realistic and consistent (budget spent roughly matches linked transactions).

### Differentiator

A **monthly close** callout: "1) Reconcile account balances. 2) Review uncategorized transactions. 3) Copy last month's budgets. 4) Move leftover to a goal." It makes the system maintainable.

### QA focus

- Spent rollups match the linked transactions (spot-check two budgets).
- Current-month views filter correctly; do not show last month.
- % used handles a zero budget.
- Credit card balance is not added as cash in a way that misleads; label the type clearly.

---

## 6. Solopreneur CRM

**Promise:** "Run the whole business from one workspace: deals, clients, projects, deliverables, and invoices — without a stack of SaaS tools."

**Buyer:** a solo consultant or 2–5 person agency doing $10k–$50k/month. They currently stitch together a CRM, a project tool, and invoices.

**Pages:** `🏠 Home` · `👥 Clients` · `💼 Deals` · `📁 Projects` · `📦 Deliverables` · `🧾 Invoices` · `📖 Start Here`

### Databases

**Clients:** Client, Industry, Status (Lead, Active, Past), Owner, Email, Website.
**Deals:** Deal, Client relation, Stage (Discovery, Proposal, Negotiation, Won, Lost), Value, Probability, Expected close, Weighted value formula, Source.
**Projects:** Project, Client relation, Deal relation, Status, Start/Due, Budget, Hours, Margin formula.
**Deliverables:** Deliverable, Project relation, Status (Backlog, In progress, Review, Done), Due, Owner, Link.
**Invoices:** Invoice, Client relation, Project relation, Amount, Status (Draft, Sent, Paid, Overdue), Issued/Due, Days overdue.

### Relations and rollups

- Deals → Clients; Projects → Clients and Deals; Deliverables → Projects; Invoices → Clients and Projects.
- Clients: Total revenue = rollup Invoices.Amount sum; Open deals = rollup Deals.Stage count (all stages).
- Projects: Deliverables count; Deliverables done; Progress formula.
- Deals: **Weighted value** = formula `prop("Value") * prop("Probability")`.
- Projects: **Margin** = formula `prop("Budget") - prop("Hours") * prop("Rate")` if a rate rollup exists; otherwise use a manual cost field.

### Views

**Home (inline):** pipeline board by Stage; active projects table; unpaid invoices table; this month's revenue callout.
**Deals:** board by Stage; table with Weighted value.
**Projects:** timeline; table with Client, Due, Margin.
**Deliverables:** board by Status; table filtered to due this week.
**Invoices:** table with Days overdue; board by Status.

### Sample data

5 clients, 8 deals (2 won, 2 lost, 4 open), 6 projects, 12 deliverables, 6 invoices.

### Differentiator

A **Monday money meeting** callout: "1) Move deals. 2) Check project margins. 3) Send unpaid invoices. 4) Pick the one deliverable that unlocks the next invoice."

### QA focus

- Weighted value recalculates when probability changes.
- Margin does not divide by zero.
- Unpaid invoices exclude drafts and paid.
- Project timeline shows all active projects without overlap confusion.

---

## Cross-archetype rules

1. **3–5 databases.** More than five is a bundle, not a template. If the buyer needs more, split it into a second product.
2. **Every database has one job.** If you cannot explain it in a sentence, cut it or merge it.
3. **Every relation answers a question.** "Which client is this for?" "What did this idea become?" If it does not, remove it.
4. **Every rollup or formula earns its place.** It must change a decision, not decorate a table.
5. **Seed the data.** 8–12 rows per database, with a realistic mix of states and relative dates.
6. **One dashboard question.** The Home page should answer "what needs my attention this week?" before anything else.
7. **Name views as questions.** "What's due this week?" beats "View 3."
8. **Leave room for the buyer.** A template is a starting point; include a "Make it yours" section in Start Here.
