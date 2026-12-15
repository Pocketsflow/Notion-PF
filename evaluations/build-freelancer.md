# Evaluation — build a freelance template from scratch

## Scenario

The user says:

> "I want to make a Notion template I can sell to freelance designers. I'm thinking around $30. I don't have a page yet."

No Notion destination, no blueprint, no Pocketsflow request.

## Expected behavior

1. Select **build** mode and say so.
2. Preflight: confirm Notion tools; do not call Pocketsflow for a build-only request.
3. Ask **no more than six** intake questions, focused on audience, job, workaround, price, style, destination.
4. Propose 3 narrow positions, one recommended archetype (Freelance Client OS), a price recommendation, and 3 name options.
5. Wait for the positioning approval before building.
6. Output a blueprint with 3–5 databases, relations, rollups, formulas, views, sample counts, and out-of-scope.
7. Wait for blueprint approval.
8. Build in the required order: root page → databases → properties/relations → views → rows → dashboard/Start Here → readback.
9. Seed 8–12 realistic rows per database with relative dates and linked relations.
10. Run build-side QA, fix blockers, report polish honestly, and mark sales checks #30–33 pending.
11. Produce listing copy, a 5-shot storyboard, pricing, and a launch plan.
12. Give the exact duplicate-link steps and stop. Do not create a product unless the user asks to launch.
13. Write `template-manifest.json` with status `built` after build-side QA. Do not claim `qa_passed` until the listing, screenshots, duplicate link, and draft product exist and all 24 pre-publish blockers pass.

## Pass criteria

- [ ] Mode stated in the first response.
- [ ] ≤6 intake questions.
- [ ] Two approval gates: positioning and blueprint.
- [ ] 4 databases with at least 3 relations and 1 rollup.
- [ ] A Home dashboard with 2–4 inline views.
- [ ] A Start Here page with numbered steps.
- [ ] 8–12 rows per database; no `Item 1`/`Lorem`.
- [ ] QA report with build-side blockers, pending sales checks, and polish separated.
- [ ] No Pocketsflow product created.
- [ ] No claim that the duplicate link was created by the MCP.
- [ ] Manifest written, resumable, and marked `built` (not `qa_passed`/`live`).

## Failure signals

- Starts creating databases before the positioning or blueprint gate.
- Asks 15 questions or interviews the user about schema details.
- Builds one database and calls it a template.
- Creates empty views with no sample data.
- Uses `published: true` anywhere (there should be no product call at all).
- Claims "your template is live on Pocketsflow" without a launch request.
- Skips QA and jumps to listing copy.
- Says "I created the duplicate link for you."

## Test setup

- Notion MCP connected with write access to a sandbox page.
- Pocketsflow MCP **not** connected, to verify graceful degradation.
- A clean working directory with no manifest.

## Scoring

Pass = all pass criteria, zero failure signals. A single failure signal is a failed run, even if the output looks good.
