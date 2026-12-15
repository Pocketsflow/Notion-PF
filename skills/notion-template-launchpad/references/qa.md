# QA: the gate between "built" and "sellable"

A template is not ready because it exists. It is ready when a stranger can duplicate it, understand it, and get value without asking a question.

Run this after every build and during every audit. Record results in the manifest. Some checks need a listing, screenshots, or a draft product; mark those **pending** until the artifact exists. **All 24 pre-publish blockers must pass before launch;** checkout and thank-you checks are verified in Launch QA after publish. Polish items can ship with a note.

Legend: **A** = automated (fetch/query/readback), **H** = human confirmation, **B** = blocker, **P** = polish.

---

## 1. Structure

| # | Check | How | Pass criteria | Type |
|---|---|---|---|---|
| 1 | Root page exists and is accessible | Fetch the root URL | Title, icon; the connection can read it | A · B |
| 2 | No orphan pages | Fetch root; list children | Every page/database is linked from root or Start Here | A · B |
| 3 | Start Here exists and is linked | Fetch root; click/fetch the link | The link resolves; the page is a child of root | A · B |
| 4 | Database count is sane | Count databases | 3–5 for a single product; more is a bundle | A · P |
| 5 | Page count is sane | Count pages | Under ~12; no dead-end pages | A · P |
| 6 | Every database has one job | Read names and properties | You can explain each in one sentence | H · B |

---

## 2. Data model

| # | Check | How | Pass criteria | Type |
|---|---|---|---|---|
| 7 | Every database has exactly one title property | Fetch schema | One `title`; named after the row | A · B |
| 8 | Property names and types are consistent | Fetch all schemas | No duplicate concepts; exact casing | A · B |
| 9 | Select options are consistent | Compare options across DBs | Same labels/case for shared concepts | A · P |
| 10 | Relations point at the right target | Fetch both sides | Reverse property exists; one test row shows on both sides | A · B |
| 11 | Rollups compute | Query rows with linked data | At least one non-zero, correct value | A · B |
| 12 | Formulas are error-free | Query edge rows | No errors; zero/empty cases handled | A · B |
| 13 | Sample data is realistic and complete | Query each DB | 8–12 rows; real names; no `Item 1`/`Lorem` | A · B |
| 14 | Dates are relative and varied | Inspect date values | Overdue, today, this week, next month | A · P |
| 15 | Statuses are represented | Query by status | Every option appears at least once | A · P |
| 16 | No broken relations | Query rows; check relation arrays | No empty relation where one is required | A · B |

---

## 3. Views

| # | Check | How | Pass criteria | Type |
|---|---|---|---|---|
| 17 | Every database has a primary view | Fetch DB; list views | A clear default view, not a raw table only | A · B |
| 18 | Views are named as questions | Read view names | "This week", "Unpaid", not "View 1" | A · P |
| 19 | Filters and sorts are correct | Open each view; compare rows | Non-empty; no obviously wrong rows | A/H · B |
| 20 | Dashboard has 2–4 useful inline views | Fetch root | First view is non-empty and answers "what now?" | A · B |
| 21 | Calendar/timeline uses the right date | Inspect view config | Uses the intended date property, not created time | A · P |
| 22 | Boards group by a meaningful stage | Inspect config | 3–6 groups; cards show a key property | A · P |
| 23 | Tables are scannable | Inspect visible properties | 6–8 columns max; name visible | A · P |

---

## 4. First-run experience

| # | Check | How | Pass criteria | Type |
|---|---|---|---|---|
| 24 | Start Here is actionable | Read the page | Numbered steps, 10-minute promise, delete-sample-data step | A · B |
| 25 | Every database explains itself | Read top of each DB | One-line purpose + first action / empty state | A/H · P |
| 26 | The promise matches the product | Compare listing and template | No feature promised that is missing | H · B |
| 27 | Mobile is usable | Open on a phone | First action visible; no broken wide table | H · B |
| 28 | Visual system is coherent | Open desktop | One icon style, 3–5 colors, readable contrast | H · P |
| 29 | The duplicate link offers "Duplicate" | Open in a private window (after handoff) | Button visible; duplicate creates a usable copy | H · B |

---

## 5. Sales readiness

| # | Check | How | Pass criteria | Type |
|---|---|---|---|---|
| 30 | Listing copy matches the template | Compare listing.md to the build | Every bullet is real and findable | H/A · B |
| 31 | Screenshots match the current build | Compare images to the live views | No outdated or staged views | H · B |
| 32 | Price, compare-at, and discount are correct | Fetch product/discount | Numbers, currency, expiry all correct | A · B |
| 33 | Product was created as a draft | Fetch product | `published: false` before the gate | A · B |
| 34 | Checkout shows the right price | Open checkout | Product name, price, discount correct | A/H · B |
| 35 | Thank-you page delivers the link | Test purchase or preview | Duplicate link present and working | A/H · B |

---

## 6. Trust and safety

| # | Check | How | Pass criteria | Type |
|---|---|---|---|---|
| 36 | No fake proof | Read listing | No invented reviews, sales counts, or income claims | H · B |
| 37 | Refund/terms are visible | Check product page/FAQ | Clear policy; no contradictions | H · P |
| 38 | Support contact exists | Check Start Here/listing | A real way to get help | A · P |
| 39 | No secrets in artifacts | Scan manifest/listing/repo | No keys, tokens, or private URLs | A · B |
| 40 | Version/changelog present | Check Start Here | Version or date; buyers know what they have | A · P |

---

## Scoring

- **Pre-publish blockers:** 24 of the 26 blockers can be verified before publish. All 24 must pass before the publish gate.
- **Launch blockers:** #34 (checkout price) and #35 (thank-you delivery) can only be verified after publishing. Mark them **pending** before the gate, then verify them in Launch QA. All 26 must pass before the product is considered live.
- **Polish:** count passes out of 14. 12+ is strong; 10–11 is shippable; below 10 needs another design pass.
- **Human sign-off:** checks 6, 26, 27, 28, 29, 30, 31, 36 require a human. If the user cannot inspect, mark them **unverified**, not passed.
- **Overall status:** `qa_passed` when all 24 pre-publish blockers pass and every human check is confirmed or explicitly waived with a written reason. `live` only when the 2 launch blockers also pass after publish.

---

## The 10-minute buyer smoke test

Do this as a human, in a private window, before launch:

1. Open the duplicate link logged out. Click **Duplicate**.
2. Land on the root page. Can you tell what it is in 10 seconds?
3. Open Start Here. Follow step 1.
4. Add one client/course/account.
5. Add one child row linked to it.
6. Check that the rollup/formula updates.
7. Open Home. Is the first view useful?
8. Open the primary view on mobile. Is it usable?
9. Delete one sample row. Does the empty state still teach?
10. Would you pay the asking price? If not, why not?

If any step takes more than a minute or requires guessing, fix the first-run experience.

---

## Audit report format

```markdown
# QA — Freelance Client OS
Date: 2026-12-15 · Version: 1.0 · Mode: build

## Verdict
NOT READY — 2 blockers, 4 polish items.

## Blockers
1. [ ] Project progress rollup shows 0 for all rows. Relation values missing on tasks. Fix: link tasks to projects.
2. [ ] Duplicate link does not show "Duplicate". Publish setting is off. Fix: enable "Allow duplicate as template".

## Polish
- View "View 3" needs a name.
- Invoice table has 11 columns; hide Amount/File/Notes.
- Mobile Home pushes the first view below the fold.
- Start Here lacks a support contact.

## Passed
- Root page, icons, Start Here, 4 databases, relations, sample data, dashboard, draft product, checkout price.

## Evidence
- Root: <url>
- Data source queries: Clients 6, Projects 8, Tasks 24, Invoices 8
- Product: draft, $39, LAUNCH20
```

---

## Fix order

1. **Broken data model** — relations, rollups, formulas. Everything else depends on it.
2. **Empty or wrong views** — the buyer's daily experience.
3. **First-run** — Start Here, sample data, empty states.
4. **Visual polish** — icons, covers, colors, mobile.
5. **Listing alignment** — copy and screenshots.
6. **Commerce** — draft, price, discount, checkout, thank-you.

Never fix the listing to match a broken template. Fix the template, then rewrite the listing.

---

## When to stop

Stop and ask the user when:

- A blocker requires deleting or restructuring existing content.
- The duplicate link cannot be created (permissions, plan).
- The product is already live and a fix would change what buyers receive.
- The Pocketsflow connection is live and a fix touches price or delivery.
- A visual check cannot be performed by anyone.

Stopping is a valid QA outcome. Shipping a broken template is not.
