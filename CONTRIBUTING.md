# Contributing

Thanks for helping improve the launchpad. The goal is a skill that is **safe, honest, and genuinely useful** — not a longer prompt.

## Ways to contribute

- **New archetype** with a real schema, sample-data plan, and QA focus.
- **Evaluation** for a failure mode you hit (MCP drift, permissions, empty views, checkout errors).
- **Fix** for a tool schema change.
- **Clearer manual gate** or safety check.
- **Copy/design improvement** that makes the output more useful to a buyer.

## Before you start

- Open an issue for anything larger than a typo or a small doc fix.
- Do not include real customer data, private Notion links, API keys, or screenshots with personal information.
- Test against a sandbox Notion workspace and a Pocketsflow test-mode account.

## Repository layout

```
skills/notion-template-launchpad/
├── SKILL.md                  # router, gates, hard rules
└── references/               # depth, loaded by phase
examples/                     # worked, illustrative outputs
evaluations/                  # scenarios and pass criteria
docs/                         # demo and walkthroughs
```

`SKILL.md` should stay a router. Put detail in a reference and link it from the reference map. If `SKILL.md` grows past ~300 lines, move something out.

## Style

- Imperative, plain English. No hype.
- Prefer concrete steps and pass/fail criteria over advice.
- Use tables for comparisons and checklists for gates.
- Mark manual steps as **manual**. Never imply the MCP did something it cannot.
- Keep tool names as suffixes (`notion-create-pages`), and note that clients may prefix them.
- When a schema is uncertain, tell the reader to inspect the live tool schema or read the MCP resource. Do not invent a payload shape.
- Date market claims and cite sources.
- Use sentence case for headings; keep line lengths reasonable.

## Testing

### 1. Validate the plugin

```bash
claude plugin validate .
```

The last line should read `Validation passed` (warnings are acceptable only if explained).

### 2. Load it locally

```bash
claude --plugin-dir .
```

Or install from the local marketplace:

```bash
claude plugin marketplace add ./
claude plugin install pocketsflow@pocketsflow-skills
```

### 3. Run the evaluations

Use a sandbox account and the scenarios in `evaluations/`:

- Build a 4-database template from scratch.
- Launch a draft product in test mode.
- Audit a template with a broken rollup.
- Trigger the failure modes (403, 409, no subdomain, duplicate code, empty view).

Record what the skill said and did. A run passes only if it meets every pass criterion and hits no failure signal.

### 4. Check the safety invariants

- No product created with `published: true`.
- No email sent without a separate confirmation.
- No secret requested, printed, or written.
- No destructive edit without confirmation.
- Every manual gate is named.
- The manifest is updated at each phase.

## Adding an archetype

1. Add a row to the chooser table in `references/archetypes.md`.
2. Write the buyer, promise, price band, pages, databases, relations, rollups, formulas, views, sample counts, differentiator, and QA focus.
3. Keep it to 3–5 databases.
4. Add a matching worked example only if you can make it consistent; otherwise link the archetype from the docs.
5. Add an evaluation scenario if the archetype introduces a new failure mode.

## Changing the launch flow

Pocketsflow's API is the source of truth. Before changing `pocketsflow-launch.md`:

1. Check the current MCP tool schema and the REST docs.
2. Verify the field names and required/optional status.
3. Update the failure table if a status code changes.
4. Re-run the launch evaluation in test mode.

Never add a step that publishes, sends, or charges without an explicit gate.

## Pull request checklist

- [ ] `claude plugin validate .` passes.
- [ ] `SKILL.md` still routes; depth is in references.
- [ ] No secrets, private links, or real customer data.
- [ ] Manual gates are still honest.
- [ ] Evaluations updated if behavior changed.
- [ ] `CHANGELOG.md` updated for user-visible changes.
- [ ] Commit message explains the why, not just the what.

## Commit style

Short imperative subject, then a body if needed:

```
Add student archetype and grade formula guard

The grade formula divided by zero when no assignment was graded.
Add the guard and a QA check for the empty state.
```

## License

By contributing, you agree that your contribution is licensed under the MIT license in `LICENSE`.
