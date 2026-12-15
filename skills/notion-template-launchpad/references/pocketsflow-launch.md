# Pocketsflow launch playbook: draft, verify, publish, checkout

Pocketsflow is the sell side. The MCP mirrors the public REST API, so field names follow the API schema. When the live tool schema differs from this file, the live schema wins.

> **Connection:** `https://www.pocketsflow.com/mcp` over OAuth. Claude Code:
> `claude mcp add --transport http pocketsflow https://www.pocketsflow.com/mcp`
> No API key is required, and none should be requested or stored.

---

## 0. Preflight (required)

Call these before creating anything:

```
get_account
get_entitlements
list_products
```

Record:

| Field | Why it matters |
|---|---|
| `mode` (test/live) | The OAuth connection is fixed to the mode chosen at consent. A live connection can charge real cards. |
| `subdomain` | Checkout creation fails without it. If missing, stop and tell the user to set it in Pocketsflow settings. |
| `currency` | Prices and discounts must match the account currency. |
| `canSell` | If the account cannot sell yet, stop before creating a product. |
| `sellingPath` / `sellingSetup` | The account's stated sales path and setup. If null, ask one question and offer to save it with `update_selling_profile` after confirmation. |
| Plan / entitlements | Some features are plan-gated. A `403 FEATURE_LOCKED` means stop, not retry. |
| Existing products | Avoid duplicate listings. If the same name exists, offer to update it instead. |

**If mode is live:** say so explicitly before any write:

> "This Pocketsflow connection is in live mode. I will create the product as a draft and will not publish without your explicit confirmation. For a first run, I recommend reconnecting in test mode."

Do not switch modes silently. The mode is chosen during OAuth consent.

---

## 1. What the product needs

A Notion template sold as a URL product needs:

1. **A name** — the listing title.
2. **A price** — and an optional compare-at price.
3. **A description** — HTML, from `listing-copy.md`.
4. **A subtitle** — one line under the title.
5. **A delivery URL** — the Notion duplicate link (`productType: "url"`, `url`).
6. **A thumbnail URL** — optional; a real screenshot is better, but it must be hosted.
7. **A product page** — `hasProductPage: "yes"` (recommended; the API expects the string `"yes"`, not a boolean).
8. **Draft status** — `published: false` (mandatory).

**Not available through the MCP:** product gallery image uploads (`images` require multipart), so the 3–5 screenshots are a manual upload in the Pocketsflow editor. The `thumbnail` field can be a hosted URL, but it is not a substitute for the gallery.

**Refund policy:** `refundPolicy` is a **policy ID**, not policy text. If you want the terms shown at checkout, create or list a policy with the refund-policy tools (when available) and attach its `_id`; otherwise state the policy in the listing and leave the field empty. Verify with `get_product` that the ID is attached. Do not pass a paragraph of text into `refundPolicy`.

**Manual gate:** the Notion duplicate link. The skill cannot create it. The user must:

1. Open the root page in Notion.
2. **Share → Publish** (or **Share to web**).
3. Enable **Allow duplicate as template**.
4. Copy the link.
5. Paste it back.

Do not create the product until a real link is in hand. A placeholder URL creates a broken product.

---

## 2. Build the listing fields

Map from `listing.md`:

| Pocketsflow field | Source | Notes |
|---|---|---|
| `name` | Listing title | Keep it under ~60 characters for the product card |
| `subtitle` | One-line promise | Outcome + audience |
| `description` | HTML description | Sanitized HTML; no scripts |
| `price` | Price recommendation | Numeric; account currency |
| `compareAtPrice` | Optional anchor | Must be a price you would actually charge |
| `productType` | `"url"` | Delivers the Notion duplicate link |
| `url` | Duplicate link | Verify it opens and offers "Duplicate" |
| `thumbnail` | Hosted screenshot URL | Optional; omit if none |
| `hasProductPage` | `"yes"` | Gives the buyer a real product page; string, not boolean |
| `ctaText` | `"buyForPrice"` | Confirm the current allowed values |
| `thankYouText` | HTML thank-you | Includes the duplicate link and next steps |
| `showSales` | `true` | Only if you have real sales; never fake it |
| `showReviews` | `true` | Reviews must be real |
| `slug` | Short, readable | Avoid dates and version numbers |
| `published` | `false` | **Always** |

### Description HTML pattern

```html
<p><strong>For freelance designers who juggle 3–8 clients.</strong> Client OS puts every project, task, and unpaid invoice on one screen — so Friday admin takes 20 minutes, not two hours.</p>

<h2>What's inside</h2>
<ul>
  <li><strong>Clients</strong> — rates, contacts, and a 30-day check-in flag.</li>
  <li><strong>Projects</strong> — status, budget, timeline, and task progress.</li>
  <li><strong>Tasks</strong> — today, this week, and a board by priority.</li>
  <li><strong>Invoices</strong> — sent, paid, and overdue, with days overdue calculated.</li>
</ul>

<h2>How it works</h2>
<ol>
  <li>Duplicate the template to your Notion workspace.</li>
  <li>Delete the sample rows and add your first client.</li>
  <li>Add a project, then tasks. The dashboard fills itself.</li>
</ol>

<h2>Who it's for</h2>
<p>Freelance designers, developers, writers, and consultants with 3–8 active clients.</p>

<h2>Who it's not for</h2>
<p>It is not accounting software and does not file taxes. It tracks invoices and projects; it does not replace your accountant.</p>

<h2>FAQ</h2>
<p><strong>Do I need a paid Notion plan?</strong> No. It works on the free plan; some views may have plan limits.</p>
<p><strong>Can I share it with my team?</strong> Yes, within one workspace.</p>
<p><strong>Do I get updates?</strong> Yes — you'll get the duplicate link again when the template is updated.</p>
```

Rules:

- No fake testimonials, review counts, or "1,000+ buyers."
- No income claims ("make $10k/month").
- No countdown timers that reset.
- Include the anti-promise; it reduces refunds.
- Use the buyer's language from the validation research.

---

## 3. Create the draft

Call `create_product` with `published: false`.

Conceptual payload:

```json
{
  "name": "Freelance Client OS",
  "subtitle": "Every client, project, and unpaid invoice on one screen.",
  "description": "<p>...</p>",
  "price": 39,
  "compareAtPrice": 49,
  "productType": "url",
  "url": "https://www.notion.so/...",
  "thumbnail": "https://.../cover.png",
  "hasProductPage": "yes",
  "ctaText": "buyForPrice",
  "thankYouText": "<p>Thanks! <a href=\"https://www.notion.so/...\">Duplicate your template here</a> and start with the Start Here page.</p>",
  "showSales": true,
  "showReviews": true,
  "slug": "freelance-client-os",
  "published": false
}
```

**Before sending:**

- Confirm the duplicate link is a real, public, duplicate-enabled link.
- Confirm the price and compare-at price are numbers, not strings.
- Confirm the currency matches the account.
- Confirm no placeholder text (`TODO`, `[link]`, `Lorem`) in the description.
- Confirm `published` is `false` in the payload. Do not rely on a default.

**After sending:**

1. Call `get_product` with the returned ID.
2. Verify: name, price, `productType: "url"`, `url`, `published` is false.
3. Record the product ID, slug, and any URLs in the manifest.
4. If the product came back published (should not happen), immediately call `update_product` with `published: false` and tell the user.

**Do not** create a second product to "fix" a field. Update the draft.

---

## 4. Launch discount (optional, recommended)

Create one clear offer. Do not stack five discounts.

```json
{
  "name": "Launch week — 20% off",
  "code": "LAUNCH20",
  "value": 20,
  "valueType": "percentage",
  "mainProductIds": ["<product-id>"],
  "active": true,
  "expiration": "2026-12-22T23:59:59.000Z"
}
```

Rules:

- `code` is uppercase, short, and memorable: `LAUNCH20`, `EARLY15`.
- `valueType` must be a supported value (`percentage` or `fixed`); confirm in the schema.
- `expiration` is ISO 8601 with a timezone. Use the user's timezone, converted to UTC.
- `mainProductIds` scopes the discount to this product; do not leave it empty unless you intend a store-wide code.
- If the code exists, pick a new one and say so. Do not overwrite an existing code without confirmation.
- Record the code and expiry in the manifest and in the launch copy.

**Verify:** fetch the discount (or list discounts) and confirm the code, value, product scope, and expiry.

---

## 5. Publish gate

Publishing makes the product purchasable and the page public. Treat it as irreversible in the moment.

Show this table and ask for an explicit **"publish"**:

| Item | Value |
|---|---|
| Product | Name |
| Price | 39 USD |
| Compare-at | 49 USD |
| Delivery | Notion duplicate link (verified) |
| Product page | Enabled |
| Discount | LAUNCH20, 20%, expires Dec 22 |
| Mode | test / live |
| Published | **draft → live** |

Then call `update_product` with `published: true`.

- Do not publish if the duplicate link is missing or broken.
- Do not publish if the description still has placeholders.
- Do not publish if the price is zero by accident.
- Do not publish on a live connection without the explicit word "publish" (not "ok" or "sure").
- If the user hesitates, keep it as a draft and give them a preview link.

**Verify:** `get_product` again. `published` must be true.

---

## 6. Checkout

Call `create_checkout_session` with the product ID:

```json
{
  "productId": "<product-id>"
}
```

Optional fields (use only if supported by the current schema): `successUrl`, `cancelUrl`, `customerEmail`, `lockEmail`, `discountCode`, `clientReferenceId`, `metadata`.

The response includes an `id` and a `url`. The URL is the buy link.

**Verification**

1. Fetch the checkout URL (HTTP 200) when web access is available. A redirect to a checkout page is fine; a 404 is not.
2. Open it in a private window if a human is available.
3. Confirm the product name and price on the checkout page.
4. Apply the discount code in the checkout UI and confirm the price changes.
5. Do not complete a real purchase unless the user explicitly asks and the connection is in test mode.

**Failure meanings**

| Status | Meaning | Action |
|---|---|---|
| `409` | The product is a draft | Publish it only after confirmation, then retry |
| `400` with no subdomain | The account has no store subdomain | Set it in Pocketsflow settings, then retry |
| `404` | Wrong product ID or deleted product | Re-check `get_product` |
| `403 FEATURE_LOCKED` | The plan does not include checkout/feature | Call `get_entitlements`, explain, stop |
| `401` | OAuth expired | Reconnect; do not ask for a key |

**Product page link:** `get_product` returns `slug` and `hasProductPage`, not a full URL. If the account has a subdomain, build `https://<subdomain>.pocketsflow.com/<slug>` and verify it with a fetch before sharing. The checkout URL from `create_checkout_session` is authoritative; if you cannot verify the product page URL, give the checkout URL and the dashboard link instead.

---

## 7. Launch assets (only on request)

### Launch email

1. Call `list_subscribers` to see if there is an audience.
2. If zero: do not create a fake send. Write a social post and a "build in public" thread instead.
3. If subscribers exist: `create_post` with a subject and HTML body. Keep it short:
   - Hook: the problem.
   - Proof: one screenshot or one specific outcome.
   - Offer: price, discount code, deadline.
   - CTA: the product page link.
4. Show the draft. **Never** call `send_post` without an explicit "send" confirmation.
5. After sending, record the post ID and time in the manifest.

### Tracked link

`create_tracked_link` for the bio or a partnership. Use a clear name (`launch-bio`, `newsletter-1`) and the product page or checkout URL. Record the returned short URL.

### Upsell / bundle

Only if a second product exists. Keep it relevant: a finance tracker upsells an invoice pack, not a habit tracker. Do not create a subscription or payment plan unless the plan supports it.

---

## 8. Post-launch checklist

Print this and check each item with the user:

- [ ] 3–5 product screenshots uploaded manually (the MCP cannot upload gallery images).
- [ ] Thumbnail looks right on the product card.
- [ ] Product page opens; title, price, and description match the listing.
- [ ] Checkout opens; price and discount are correct.
- [ ] Test purchase completed in test mode (if available).
- [ ] Thank-you page delivers the duplicate link and the Start Here instruction.
- [ ] Duplicate link actually offers "Duplicate" to a logged-out viewer.
- [ ] Launch email sent (only if confirmed) or social posts scheduled.
- [ ] Discount expiry is correct and the code is active.
- [ ] Refund policy is visible and accurate.
- [ ] Analytics/tracked link is recording.
- [ ] Manifest status is `live` with product ID, checkout URL, and discount code.
- [ ] First-week plan: reply to every buyer, ask for one review, ship one improvement.

---

## 9. Failure handling

| Symptom | Response |
|---|---|
| `401 Unauthorized` | Reconnect OAuth. Never ask for an API key. |
| `403 FEATURE_LOCKED` | Call `get_entitlements`; name the plan/feature; stop. Do not retry. |
| `403 EMAIL_SENDING_PAUSED` | Email sending is paused on the account. Do not retry; tell the user to resolve it in Pocketsflow. |
| `403 EMAIL_SENDER_NOT_VERIFIED` | Verify the sender email in Pocketsflow before sending. |
| `403 PAID_PLAN_REQUIRED` | Campaign sending is plan-gated. Drafts stay free; stop and explain. |
| `429 DAILY_SEND_LIMIT` | The account hit its daily email limit. Wait or split the audience; do not loop. |
| `404` on product | Re-check the ID; the product may have been deleted. |
| `409` on checkout | The product is still a draft. Publish only after confirmation. |
| `400` no subdomain | Set the store subdomain; retry. |
| `422` validation | Read the field-level error; fix the exact field. Do not resend blindly. |
| `429` rate limit | Honor `Retry-After`; back off; resume sequentially. |
| Discount code exists | Choose a new code; tell the user. |
| Product published by mistake | Unpublish immediately; verify; tell the user. |
| Live mode surprise | Stop before the next write; explain; ask whether to continue. |

---

## 10. Safety rules (repeat)

- `published: false` on every create. No exceptions.
- No publish, send, refund, or delete without explicit confirmation.
- No secrets in files, prompts, commits, or screenshots.
- No fake sales, reviews, or urgency.
- No income guarantees.
- No copying a competitor's product page or template.
- Test mode first; live mode only with eyes open.
- Record every ID and URL in `template-manifest.json`.

---

## 11. Manifest block

```json
{
  "status": "live",
  "pocketsflow": {
    "mode": "test",
    "product_id": "prod_...",
    "product_url": "https://...",
    "checkout_url": "https://...",
    "discount_code": "LAUNCH20",
    "discount_expires": "2026-12-22T23:59:59.000Z",
    "published_at": "2026-12-15T18:30:00.000Z"
  }
}
```

The manifest is the source of truth for a later session. If it says `live`, verify the product still exists before changing anything.
