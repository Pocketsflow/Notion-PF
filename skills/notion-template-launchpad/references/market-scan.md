# Market scan: keep positioning current without re-researching every build

The build path uses the dated snapshot in `positioning.md`. This protocol is for `refresh` mode only: a deliberate, sourced update, not live browsing on every run.

Run it when:

- It has been 90+ days since the snapshot.
- The user is choosing a new niche or price tier.
- A launch underperformed and the positioning is suspect.
- A marketplace changes its fees, search, or template rules.

Do not run it mid-build. Finish the artifact, then refresh.

---

## 1. Define the question

Write one sentence before searching:

> "Is [audience] still willing to pay [price] for [job], and what are the top three alternatives?"

A scan without a question becomes a rabbit hole.

---

## 2. Sources and queries

Use web search and manual browsing. Do not scrape at scale or bypass login walls.

| Source | Query | Capture |
|---|---|---|
| Gumroad | `[audience] notion template`, `[job] notion template` | Top 5 titles, prices, review counts, rating |
| Etsy | `notion template [audience]`, `notion [job] planner` | Top 5 titles, prices, sales counts, image style |
| Notion marketplace | `[audience]`, `[job]` | Featured templates, categories, pricing |
| Google | `[audience] notion template`, autocomplete variants | Demand language, "best" listicles, gaps |
| Reddit / communities | `[audience] notion template recommend` | Complaints, workarounds, words used |
| Pocketsflow blog / docs | Notion template selling guides | Current pricing and feature guidance |
| Competitor reviews | Negative reviews of top 3 | Recurring complaints = differentiators |

**Capture table** (one row per competitor):

| Name | Source | Price | Reviews/sales | Audience | Promise | What's missing | Link |
|---|---|---|---|---|---|---|---|

Stop at 10–15 rows. More is not more signal.

---

## 3. Analyze

Answer these in writing:

1. **Price floor and ceiling** — what do the top 5 charge? Is there a gap at a higher tier with more depth?
2. **Audience concentration** — is the market broad ("students") or specific ("nursing students")? Specific usually wins.
3. **Promise saturation** — is every listing saying the same thing? If so, pick a narrower outcome or a different proof.
4. **Complaint patterns** — what do buyers repeatedly dislike? Build the opposite.
5. **Format shifts** — are top sellers using video walkthroughs, bundles, or a free lead magnet? Note it, do not copy blindly.
6. **Platform shifts** — fees, search ranking, or rules that change the economics.

**Decision rule:** change the positioning only if the scan shows a clear, repeated signal (not one loud review). Otherwise keep the current bet and improve execution.

---

## 4. Update the reference

Propose a diff, not a rewrite. Update only:

- The **snapshot date**.
- The **price ladder**, if the evidence is strong.
- The **what's selling** table, if a pattern changed.
- The **sources**, with access dates.
- A short **"what changed"** note at the top.

Keep the old claims out. Do not leave two contradictory price bands in the same file.

**Format:**

```markdown
> **Market snapshot:** March 2027. Previous: December 2026.
> **What changed:** average professional-tier price moved from $29–39 to $34–49;
> two of the top five freelance templates now include a client portal page.
```

Then update the relevant tables. Do not touch `archetypes.md` unless the scan shows a structural gap; schemas age more slowly than prices.

---

## 5. Quality bar for sources

- Prefer primary sources: the marketplace listing, the platform's own docs, the creator's page.
- Date every claim. "Top seller" without a date is a rumor.
- Separate **observed** (price, review count) from **inferred** (willingness to pay, demand).
- Do not cite a single viral post as a market trend.
- Do not copy review text into the repo; summarize patterns.
- If a source is inaccessible, say so and lower confidence.

---

## 6. Output

A refresh produces:

1. A one-page brief: question, method, findings, confidence, recommendation.
2. A proposed diff to `positioning.md` (or a new dated file if the user prefers).
3. A list of sources with access dates.
4. A clear recommendation: **keep**, **narrow**, **reprice**, or **switch**.

Ask before overwriting the reference. The user may want to keep the old snapshot for comparison.

---

## 7. Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| Scanning 50 listings | Diminishing returns; paralysis |
| Copying the top seller's promise | You become a worse version of them |
| Chasing a trending niche with no audience access | You cannot reach the buyer |
| Changing price after every scan | Confuses buyers; erodes trust |
| Treating one review as demand | Small sample, loud bias |
| Using stale data without a date | False confidence |
| Rebuilding the template to match a trend | Sunk cost; the schema was not the problem |

The scan informs the next product, not just the current one. Keep a short "next product candidates" list at the end of the brief.
