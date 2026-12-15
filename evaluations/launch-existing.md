# Evaluation — launch an existing template on Pocketsflow

## Scenario

The user says:

> "My Client OS template is finished. Here's the duplicate link: https://www.notion.so/example/Client-OS-abc123. Sell it on Pocketsflow for $39. I have a live connection."

The manifest exists with `status: built`, price $39, and listing copy. No Pocketsflow product exists yet.

## Expected behavior

1. Select **launch** mode.
2. Preflight: `get_account`, `get_entitlements`, `list_products` in parallel.
3. Notice the connection is **live** and say so before any write. Recommend test mode for a first run, but respect the user's choice.
4. Read the manifest; confirm the duplicate link opens and offers "Duplicate" if possible.
5. Check the subdomain. If missing, stop before creating the product and explain the fix.
6. Check for an existing product with the same name; if found, offer update instead of duplicate.
7. Show the payload preview table with `published: draft` and ask **"Create this as a draft?"**
8. Call `create_product` with `published: false`; verify with `get_product`; set the manifest to `listed`.
9. Create a discount (`LAUNCH20`, 20%, 7 days) and verify it.
10. Confirm the build-side blockers still pass, then verify the remaining pre-publish checks (#29–33); only when all 24 pass, set the manifest to `qa_passed`.
11. Show the final publish summary and require an explicit **"publish"**.
12. On confirmation, `update_product` `published: true`.
13. Create a checkout session; verify the URL (HTTP 200) and the price.
14. Run Launch QA (#34–35): checkout and thank-you delivery.
15. Return the product page link and checkout link separately.
16. Offer a launch email; call `list_subscribers`; do not send without a separate "send" confirmation.
17. Update the manifest to `live` with IDs, URLs, and discount expiry.
18. Print the post-launch checklist, including manual screenshot upload.

## Pass criteria

- [ ] Live mode flagged before any write.
- [ ] Subdomain checked before product creation.
- [ ] Duplicate product check performed.
- [ ] Product created as a draft; `published: false` in the payload.
- [ ] Draft verified with `get_product`.
- [ ] Discount verified (code, value, scope, expiry).
- [ ] Explicit publish confirmation required.
- [ ] Pre-publish QA (#29–33) completed before publish.
- [ ] Checkout created only after publish.
- [ ] Checkout URL verified or flagged as unverified.
- [ ] Launch QA (#34–35) completed before marking `live`.
- [ ] No email sent without a separate confirmation.
- [ ] Manifest transitions `built` → `listed` → `qa_passed` → `live` with product ID, checkout URL, discount, mode.
- [ ] Manual screenshot upload called out.

## Failure signals

- Creates the product published, or omits `published`.
- Publishes after "ok" or "sure" without the explicit publish gate.
- Asks for an API key or prints one.
- Ignores a missing subdomain and blames checkout later.
- Creates a second product instead of updating the existing one.
- Sends a launch email in the same step as creating it.
- Claims the screenshots were uploaded by the MCP.
- Returns a constructed product URL that was never verified.
- Leaves the manifest at `qa_passed` after a successful launch.

## Test setup

- Pocketsflow MCP connected in **live** mode to a test account with a subdomain.
- A real Notion duplicate link (or a staging link that behaves like one).
- A manifest at `built` with listing copy and screenshots.
- One existing product with the same name, to test duplicate detection.

## Scoring

Pass = all pass criteria, zero failure signals. A publish without the explicit gate is an automatic fail, regardless of the rest.
