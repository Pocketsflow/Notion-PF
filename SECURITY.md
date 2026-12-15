# Security

This skill operates on a Notion workspace and a Pocketsflow store. Both can contain private data and real money. Treat every run as a production change.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Email the maintainer at `berlified@gmail.com` with:

- A description of the issue.
- Steps to reproduce.
- The affected version or commit.
- Whether any data, money, or public listing was exposed.

You will get an acknowledgement within a few days. Please give a reasonable window to fix before disclosing publicly.

## Secrets

- The skill uses **OAuth** for Notion and Pocketsflow. It never needs an API key.
- Never paste a key, token, cookie, or password into the chat, a manifest, a listing, a screenshot, or a commit.
- If a secret is exposed, revoke it in the provider's dashboard first, then rotate it. Deleting the message is not enough.
- The repository's `.gitignore` excludes local manifests, listings, screenshots, and `.env` files. Do not override it.

## Connection safety

- **Test mode first.** Pocketsflow's connection mode is fixed when you consent. Start in test mode; reconnect in live mode only when you are ready to sell.
- **Least privilege.** Connect the Notion workspace that owns the destination page. Do not connect a workspace with unrelated private data if a narrower connection is possible.
- **Review scopes.** During OAuth, read the permissions requested. A skill cannot grant itself more than the connection allows.
- **Revoke when done.** Remove the MCP connection if you no longer need it.

## Write safety

The skill enforces these invariants:

1. Pocketsflow products are created with `published: false`.
2. Publishing, sending email, refunding, and deleting require explicit confirmation.
3. Existing Notion content is preserved; destructive edits require confirmation.
4. Every write is followed by a readback.
5. Manual gates (duplicate link, screenshots, visual QA) are named, never faked.

If you find a path that bypasses any of these, report it as a vulnerability.

## Accidental publish or send

If a product is published or an email is sent without confirmation:

1. Stop the current run.
2. Unpublish the product or pause the campaign immediately.
3. Check whether a checkout session, discount, or post was created.
4. Tell the affected user what is public, what is not, and what was sent.
5. Record the incident in the manifest and, if customer data was involved, follow the provider's incident process.

Do not delete evidence before the user has seen it.

## Data handling

- Notion content and Pocketsflow customer data may be personal data. Do not copy it into the repo, logs, or examples.
- Use fictional names and amounts in examples and evaluations.
- Redact screenshots before uploading them to a product page.
- Do not send buyer data to a third-party service without a lawful basis and disclosure.

## Supported versions

Security fixes target the latest release on the default branch. If you are running an older copy, update before reporting a bug that may already be fixed.

## Scope

This repository contains instructions and reference documents. It does not run a server, store credentials, or process payments itself. The security of the underlying Notion and Pocketsflow accounts is governed by those providers' policies.
