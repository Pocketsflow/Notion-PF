# Notion build playbook: from blueprint to verified workspace

This is the execution layer. Read it before the first Notion write. The goal is a workspace that is structurally correct, visually coherent, and full of data that proves it works.

> **Schema drift is normal.** Tool input shapes change. Read the current tool schema and the MCP resources before writing. If a payload shape in this file conflicts with the live schema, the live schema wins.

---

## 0. Before the first write

### Read the live resources

Notion MCP exposes documentation resources that are more accurate than any memorized DSL:

- `notion://docs/view-dsl-spec` — **required before creating or updating any view.**
- `notion://docs/database-page-layouts` — **required before changing a database's page layout.**

If the server exposes a content-format or enhanced-markdown resource, read that too before authoring complex page layouts.

### Confirm the destination

- Ask for the parent page URL, or create a new private root page.
- `notion-fetch` the destination once. Confirm the connection can write.
- Do not run a search loop to "find a good place." One fetch is enough.

### Plan the graph

Write down, in order:

1. Root page.
2. Databases, with target databases before any database that relates to them.
3. Properties (including relations, rollups, formulas).
4. Views (database tabs first, inline dashboard views second).
5. Sample rows in dependency order.
6. Dashboard content and Start Here.

This order avoids the two most common rebuilds: a relation pointing at a database that does not exist yet, and a rollup referencing a relation that has no values.

### Budget the calls

A 4-database build should take roughly 30–60 tool calls, not 200.

- Fetch once per object you need to inspect; do not re-fetch after every write.
- Batch rows: 5–10 pages per `notion-create-pages` call.
- Parallelize independent reads, not dependent writes.
- Never search for a page you just created; use the returned ID/URL.

---

## 1. Create the root page

Use `notion-create-pages`.

Conceptual payload:

```json
{
  "parent": { "page_id": "<destination-page-id>" },
  "pages": [
    {
      "properties": { "title": "Freelance Client OS" },
      "icon": "🗂️",
      "cover": "<stable-image-url-or-omit>",
      "content": "> 🚀 **Start here:** [Open the setup guide](START_HERE_URL)\n\nOne-line promise.\n\n> 💡 **How this works** — Add a client, then a project, then tasks. Invoices link to both."
    }
  ]
}
```

Notes:

- When the user has no destination, omit `parent` or use `creation_mode: "draft"` to create a durable private page. Do not combine `creation_mode` with a parent.
- Use `START_HERE_URL` as a placeholder; replace it after the Start Here page exists. Do not leave a dead link.
- Keep the initial content short. Views will be appended; long prose at the top pushes the dashboard down.
- Pass `allow_async: true` for most page writes. If the tool returns an `async_task`, poll `notion-get-async-task` with its `task_id` until it reaches `succeeded` before creating children. If it fails, read the error and split the content.
- Read the `warnings` array. A clean create has none. `property_autofix` means the key was repaired; use the returned key in later calls.
- Record `root_page_id` and `root_page_url` immediately.

**Verify:** `notion-fetch` the new page. Confirm title, icon, and that the page is a child of the intended parent.

---

## 2. Create the databases

Use `notion-create-database` once per database, parented to the root page.

Conceptual payload:

```json
{
  "parent": { "page_id": "<root-page-id>" },
  "title": "Clients",
  "properties": {
    "Client": { "title": {} },
    "Status": {
      "select": {
        "options": [
          { "name": "Lead", "color": "gray" },
          { "name": "Active", "color": "green" },
          { "name": "Paused", "color": "yellow" },
          { "name": "Past", "color": "default" }
        ]
      }
    },
    "Rate": { "number": { "format": "dollar" } },
    "Email": { "email": {} },
    "Last contact": { "date": {} }
  }
}
```

Rules:

- **One title property per database.** Name it after the row, not "Name" if a better noun exists.
- **Select options are exact strings.** The same string is used in sample rows, filters, and formulas. "In progress" ≠ "In Progress."
- **Keep the first build to the properties the views need.** Extra properties can be added later with `notion-update-data-source`.
- **Number formats matter.** Use `dollar`, `percent`, `number`, or `number_with_commas` deliberately.
- **Do not create computed properties as plain numbers.** Rollups and formulas must be created as such, or they will not update.
- **Status vs select:** use `select` unless you can verify `status` groups after creation. A broken status property is worse than a clean select.

Record every `database_id`, `data_source_id`, and URL. You will need the data source ID for relations, queries, and inline views.

**Verify:** fetch each database and confirm the property list and types. A title property that came back as `rich_text` is a failed create; fix it before adding rows.

### Changing a data source later

`notion-update-data-source` is how you add or change properties after creation. Two traps:

1. **Select, multi-select, and status options are replaced, not merged.** When you update one of these properties, include **every option you want to keep**. Omitting an option removes it and can blank existing rows. Fetch the property first, copy the current options, add the new one, then send the full list.
2. **Page layout changes go in a separate call.** Do not send `page_layout` in the same call as property changes; the server rejects the combined payload. Update properties first, then update the layout, or vice versa.

After any data-source update, fetch the database and confirm the option list, the property types, and at least one existing row still hold their values.

---

## 3. Relations, rollups, and formulas

### Relations

If the target database already exists, include the relation in the new database's property payload. The exact shape follows the current API relation schema; conceptually:

```json
{
  "Client": {
    "relation": {
      "data_source_id": "<clients-data-source-id>",
      "type": "dual_property",
      "dual_property": { "synced_property_name": "Projects" }
    }
  }
}
```

- Use the **target data source ID**, not the target page ID.
- A dual property creates the reverse relation on the target. Name it clearly ("Projects", "Invoices").
- If the relation is one-way, use a single property; the buyer usually benefits from the reverse view, so prefer dual unless it clutters.
- If you must add a relation later, use `notion-update-data-source` and then re-fetch the target to confirm the reverse property appeared.

**Verify:** fetch the target database. The synced property should exist. Then create one test row with a relation and confirm the reverse side shows it. If the reverse is empty, the relation value was not written.

### Rollups

A rollup needs a relation property on the same database and a target property on the related database.

```json
{
  "Task count": {
    "rollup": {
      "relation_property_name": "Tasks",
      "rollup_property_name": "Task",
      "function": "count"
    }
  },
  "Tasks done": {
    "rollup": {
      "relation_property_name": "Tasks",
      "rollup_property_name": "Done",
      "function": "checked"
    }
  }
}
```

- `relation_property_name` is the **name of the relation property**, not the target database name.
- `rollup_property_name` is the **name of the property on the related row**.
- Common functions: `count`, `count_values`, `sum`, `average`, `min`, `max`, `checked`, `unchecked`, `percent_checked`, `earliest_date`, `latest_date`, `date_range`, `show_unique`, `unique`.
- Rollups cannot be written directly. They compute from linked rows.
- If a rollup is empty, check the relation values on the rows before changing the rollup.

### Formulas

```json
{
  "Progress": {
    "formula": {
      "expression": "if(prop(\"Task count\") == 0, 0, prop(\"Tasks done\") / prop(\"Task count\"))"
    }
  }
}
```

- Use exact property names inside `prop("...")`.
- Guard every division with a zero check.
- `if(condition, true, false)`; equality is `==`; text uses double quotes.
- Dates: `now()`, `today()`, `dateBetween(a, b, "days")`, `formatDate(date, "MMM D")`.
- If a formula returns an error, test it on one row with literal values before blaming the schema.
- Format percentages with the number format on the property, not by appending `%` in the formula (unless the output is text).

**Verify:** create one row with values that make the formula non-trivial (not zero, not empty). Fetch the row and confirm the computed value. Then create the rest.

---

## 4. Views

### Read the DSL first

Read `notion://docs/view-dsl-spec` **before** creating a view. Do not invent filter or sort syntax. The DSL supports, at minimum:

- View types: table, board, list, calendar, timeline, gallery, form, chart, map, dashboard.
- Filters, sorts, grouping, visible/hidden properties, and display options.
- Board grouping and column order.
- Calendar/timeline date properties.

The exact keys are in the resource. Use them verbatim.

### Two kinds of views

1. **Database tab view** — belongs to the database. Use `notion-create-view` with the `database_id`.
2. **Inline linked view** — embedded on the dashboard. Use `notion-create-view` with `parent_page_id` plus the `data_source_id`.

Create the database tab views first; they are the buyer's working views. Then create the inline views for Home.

### Recommended first set

For each database:

- **Primary working view** — the one the buyer opens daily (list/board).
- **Pipeline view** — board grouped by status/stage.
- **Time view** — calendar or timeline, if there is a date.
- **Full table** — all records, 6–8 visible properties.

For Home, inline only 2–4 views. More than that is a dashboard, not a decision surface.

### View creation order

1. Create the view with a clear name and the right type.
2. Apply the date property for calendar/timeline.
3. Apply grouping for boards.
4. Apply filters and sorts.
5. Hide properties that do not belong.
6. If the response includes a `warnings` array, read it. A `no_match` or ignored-filter warning means the view was created with a safe fallback rather than what you asked for.
7. Fetch the database and confirm the view exists with the right name.
8. Ask the user to open it and confirm it is not empty or broken.

**Do not** create a view with a filter that references a property that does not exist. It may be created but render empty. Build the property first, then the view.

### Inline view placement

Inline views append to the page. Plan for it:

- Create the root page with a short intro and the Start Here callout first.
- Create inline views next; they land below the intro.
- Append the "Quick links" and "How to use" sections after the views.
- If a section must sit above a view, use `notion-update-page` with `update_content` to insert it relative to a unique placeholder, then verify the order in a fetch. `update_content` returns `warnings`; `no_match` means the old text was not found and **nothing was inserted**. Fix the placeholder and retry, or use `replace_content` if you can rewrite the whole section safely. If the content API cannot position blocks reliably, stack sections instead of forcing a layout.

---

## 5. Sample rows

Seed data after the schema and views exist. This is what makes the template feel real and proves the rollups work.

### Dependency order

1. Independent databases first: Clients, Companies, Courses, Accounts, Ideas.
2. Child databases next: Projects (link Clients), Assignments (link Courses), Transactions (link Accounts).
3. Grandchild databases last: Tasks (link Projects), Invoices (link Clients + Projects), Interviews (link Applications).

### Batch size

- 5–10 pages per `notion-create-pages` call.
- If a call fails on one row, split the batch and retry; one bad select option can reject the batch.
- Capture returned page IDs. If the response does not preserve order, query the data source and map by title.

### Relation values

Use the current tool schema. Typically a relation accepts an array of page IDs or URLs:

```json
{
  "Client": ["<client-page-id>"],
  "Project": ["<project-page-id>"]
}
```

If the tool expects objects, use `[{ "id": "..." }]`. Do not guess; inspect the schema. After the first row, fetch it and confirm the relation landed.

### Realistic data

- Names, companies, projects, and amounts that sound like a real month.
- Dates relative to today: at least one overdue, one due this week, one next month, one done.
- Cover every status option at least once.
- Link rows so rollups compute real numbers.
- No `Item 1`, `Test`, `Lorem ipsum`, or `John Doe`.

### Dates relative to today

Compute ISO dates before creating rows. Example offsets for a build on a Tuesday:

| Relative | Offset | Use |
|---|---|---|
| 5 days ago | today − 5 | Overdue invoice/task |
| 2 days ago | today − 2 | Recently applied/contacted |
| today | today | Due today |
| +2 days | today + 2 | Due this week |
| +7 days | today + 7 | Next week |
| +21 days | today + 21 | Next month |

Use the user's timezone for "today." Do not use a hardcoded date from an example.

**Verify:** query each data source in rows mode with its `data_source_url` (not the `data_source_id`) and a `limit` of 100 or less. Rows mode returns one page and no cursor, so keep every template database under 100 rows — which the 8–24 row sample-data targets do. Count the rows, spot-check two relations, and confirm one rollup is non-zero. If a rollup is zero, the relation values are missing or the rollup target is wrong.

---

## 6. Dashboard and Start Here

### Dashboard content

After inline views exist, append:

- A **Friday review** or **Sunday reset** callout (3–4 steps).
- A **Quick links** section with links to every database and Start Here.
- A **Legend** if statuses use colors.
- A **"Make it yours"** toggle: rename views, hide properties, change colors, add your own.

Keep the dashboard to one screen. If it scrolls for three screens, cut a section.

### Start Here page

Create it as a child of the root page with `notion-create-pages`, then update the root's placeholder link.

Content:

1. Welcome and the 10-minute promise.
2. Numbered setup steps, including "delete the sample rows."
3. One sentence per database.
4. How the pieces connect (client → project → task → invoice).
5. FAQ (5 questions max).
6. Support contact and version/date.

**Verify:** fetch the root page and confirm the Start Here link resolves (the page ID in the URL matches the created page). Click it if the client can open links.

### Database page layouts

Read `notion://docs/database-page-layouts` first. Apply a layout only if it improves the record page:

- Show the 4–6 properties that matter.
- Put a short "how to use this record" callout at the top.
- Link related views.
- Do not hide the title or the status.

If the layout tool is unavailable or fails, leave the default layout. A working default is better than a broken custom layout.

---

## 7. Verification (required)

A write is not done until it is read back.

### Structural checks

1. `notion-fetch` the root page: title, icon, cover, child databases, Start Here link.
2. Fetch each database: property names, types, select options, relations, rollups, formulas.
3. Confirm every relation points at the intended data source; confirm the reverse property exists.
4. Confirm every rollup's relation and target property names are exact.
5. Query each data source in rows mode via `data_source_url` with `limit: 100`: row count and two spot-checks. If a result exceeds 100 rows, the template is too heavy for this workflow; split the database.
6. Confirm every inline view exists on Home and every database has its primary view.
7. Confirm no `warnings` were ignored. Every create, update, and view call should have been read; `no_match`, `indentation_mismatch`, and `property_autofix` all mean something needs a second look.
8. Confirm no placeholder text remains: `START_HERE_URL`, `TODO`, `Lorem`, `Item 1`.

### Behavioral checks

- Open a client row: do their projects and invoices appear?
- Open a project row: does progress compute from tasks?
- Open an invoice row: is days overdue correct for a paid and an unpaid invoice?
- Open a course row: does the grade show "—" when nothing is graded?
- Open the Home page: is the first view non-empty?

### Visual checks (human)

The skill cannot see rendered Notion. Ask the user to confirm:

- The cover and icons look right.
- The dashboard fits one screen on desktop.
- The mobile view is usable.
- The views are not empty or mis-filtered.

If the user cannot check, mark visual QA as **unverified**, not passed.

---

## 8. Common failures and fixes

| Failure | Likely cause | Fix |
|---|---|---|
| `validation_error` on property | Wrong type shape or a missing title | Fetch the database schema; match the exact type |
| Select option rejected | String mismatch or option missing | Add the option first; use exact case |
| Relation rejected | Used page ID instead of data source ID, or wrong target | Fetch the target; use its `data_source_id` |
| Relation empty after write | Value not written or wrong property name | Fetch the row; rewrite with the page ID array |
| Rollup shows 0 | No linked rows, or wrong target property | Link one row manually; re-check the rollup names |
| Formula error | Property name typo, unguarded division, wrong quotes | Test with literals; use exact `prop("Name")` |
| View empty | Filter too strict or property missing | Remove filters, confirm rows, re-add one at a time |
| View create fails | Used the wrong parent form or invalid DSL | Read `notion://docs/view-dsl-spec`; use DB tab or page+data source correctly |
| Select options disappeared after update | `notion-update-data-source` replaces the option list | Re-fetch, re-add every option you meant to keep, restore affected rows |
| `page_layout` update rejected | Sent in the same call as property changes | Split into two calls: properties first, layout second |
| `update_content` did nothing | The `old_str` did not match (`no_match` warning) | Fetch the page, copy the exact text, retry; do not assume it applied |
| Content too large | One page with too many blocks | Split into child pages; use async and poll |
| Duplicate databases | Re-ran the build without checking | Search the root; update the existing database instead of creating another |
| 401/403 | Integration lacks access | Share the page with the connection; reconnect |
| 429 | Too many writes | Back off, reduce batch size, retry sequentially |

---

## 9. Manual gates (cannot be automated)

State these plainly; do not pretend the MCP did them.

| Gate | Why | What the user does |
|---|---|---|
| **Duplicate link** | No MCP tool creates a public share/duplicate link | Share → Publish → Allow duplicate as template → Copy link |
| **Database "New page" templates** | `notion-create-pages` can **apply** an existing database template, but no MCP tool **creates** the template itself | Add the template manually in Notion, then the skill can apply it. Or use a "Duplicate this example row" instruction so the template works without one. |
| **Button automations** | No MCP tool for buttons | Add buttons manually if desired; the template must work without them |
| **Synced blocks** | No MCP tool for synced blocks | Add manually, or use linked pages |
| **Product screenshots** | Pocketsflow images require multipart upload | Capture 3–5 screenshots and upload in the product editor |
| **Publish decision** | Money and reputation | Explicit human confirmation |

---

## 10. Build report

When the build is done, write this to the manifest and show the user a short summary:

```json
{
  "status": "built",
  "notion": {
    "root_page_id": "...",
    "root_page_url": "...",
    "databases": [
      { "name": "Clients", "database_id": "...", "data_source_id": "...", "rows": 6 }
    ],
    "views": ["This week", "Active projects", "Unpaid invoices"]
  },
  "qa": { "phase": "build", "passed": false, "blockers": 0, "blocker_ids": [] },
  "next": "Run QA, then create the duplicate link"
}
```

Then run `references/qa.md`. Do not call the template sellable before the QA gate passes.
