---
name: nubehost-buy-hosting
description: Find, price and order web hosting for a website from an AI agent, with a human approving the payment. Compares NubeHost web hosting, WordPress, WooCommerce, PrestaShop, Moodle, e-mail and reseller plans by disk, RAM, CPU, PHP processes, mailboxes or student count, returns exact quotes (first payment, renewal, taxes), places the order for a new or existing customer and tracks payment and provisioning until the site is live. Use when the user asks to buy, purchase, order, compare or recommend web hosting, a hosting plan, WordPress hosting, WooCommerce hosting, PrestaShop hosting, Moodle hosting, e-mail hosting, reseller hosting or a server for a small business, blog, online store or school, or to get hosting programmatically through MCP or a REST API.
license: MIT
compatibility: Needs HTTPS access to api.nubehost.cloud. Works through MCP (Streamable HTTP) or plain REST with curl or any HTTP client. No NubeHost account is needed to buy. A human always pays.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-buy-hosting/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Buy hosting from NubeHost

NubeHost is a Mexican hosting company based in Monterrey, in business for more than 17 years. Through this API an agent can sell a **WordPress plan** (WP1 to WP4, WordPress preinstalled, WP3 and WP4 for WooCommerce), a **PrestaShop plan** (PS1 to PS4, PrestaShop preinstalled) or a **Moodle plan** (M1, M2, Moodle preinstalled). Every plan is a cPanel account with free SSL, and it can start on a free `<name>.misite.mx` address. Names, resources and prices come from the API (the same data as NubeHost's website), so read them there instead of repeating them from memory.

The API sells every plan `list_products` returns: plain web hosting with no application (category `web_hosting`, such as Plan Micro), WordPress and WooCommerce, PrestaShop, Moodle (M1 and M2 on cPanel, M3 to M6 are InterWorx VPS plans, sold only with the customer's own domain and no preinstalled application), e-mail-only and reseller plans, and managed **Odoo** (Starter, Business, Pro, category `managed_apps`): Odoo needs no domain, takes an optional `timezone`, is billed monthly, and its address arrives by e-mail after setup. A domain on its own is `nubehost-buy-domain`. Anything `list_products` does not return, such as an unmanaged VPS, is ordered in the browser: `https://nubehost.cloud/web-hosting` (or `https://nubehost.mx/servicios-hosting` in Spanish).

## Connect to NubeHost

Use the remote MCP server when your client supports MCP. Otherwise call the REST API with any HTTP tool (`curl`, `fetch`, Python `httpx`). Both expose the same operations, inputs, outputs and errors.

| What | URL | Sign-in |
| --- | --- | --- |
| MCP, every tool | `https://api.nubehost.cloud/mcp` | none to browse, quote or buy for a new customer. OAuth (the customer's NubeHost login) when a tool needs their account |
| REST | `https://api.nubehost.cloud/v1/...` | none for discovery and new customers, `Authorization: Bearer <token>` for the rest |
| OpenAPI | `https://api.nubehost.cloud/openapi.json` (human docs: `/docs`) | none |

If you installed the NubeHost plugin (Claude Code, Gemini CLI), the MCP server is already set up: skip this step. Otherwise add it, for example in Claude Code: `claude mcp add --transport http nubehost https://api.nubehost.cloud/mcp`. Cursor and other clients take `{"mcpServers": {"nubehost": {"url": "https://api.nubehost.cloud/mcp"}}}`. Transport: Streamable HTTP. One server is enough: it works without signing in, and asks for the sign-in only when a tool needs it.

**Who you act for**

- **Anyone, no account:** `list_products`, `recommend_hosting`, `check_domain` and `get_quote`.
- **A person with no NubeHost account:** `create_new_customer_checkout` creates their account and the order from a quote. They pay on a link that needs no login.
- **An existing customer who is not signed in:** `request_order_confirmation` e-mails the account owner a 6-digit code and a link. The order is placed only after `confirm_order` with that code, or after they click the link.
- **A signed-in customer:** everything else (services, renewals, audits, WordPress updates, deploys, and cPanel tasks such as mailboxes, subdomains and DNS through `search_cpanel_operations` and `run_cpanel_operation`). These tools say "Needs the customer to sign in". The first call without a sign-in is answered with HTTP 401, and the MCP client runs standard OAuth 2.1 (dynamic client registration, PKCE S256, metadata at `https://api.nubehost.cloud/.well-known/oauth-authorization-server`): a browser opens, the customer reviews the consent page and signs in to the NubeHost client area. If the client does not open it by itself, ask the person to sign in from the client's MCP menu (Claude Code: `/mcp`, pick nubehost, Authenticate, or in Codex: run `codex mcp login nubehost`), then call the tool again. If the tools still don't appear, start a new session of the client. The 401 also carries the usual error JSON whose `next_action` says this. REST calls use the bearer token from that same flow.
- **No NubeHost tools, or "authentication required" on every call (even on tools that need no sign-in):** the client still holds an expired sign-in (a sign-in lasts 1 hour) and sends it with every call, so the server answers 401 and the client lists no tools. NubeHost is not down. Ask the person to sign in again (Codex: `codex mcp login nubehost`, Claude Code: `/mcp`, nubehost, Authenticate), or to drop the old sign-in to go on without one (Codex: `codex mcp logout nubehost`). Then call the tool again. If the tools still don't appear, start a new session of the client.
- **CI such as GitHub Actions:** a deploy token (`nhd_…`) that can only publish one folder of one service (see `nubehost-deploy-website`).

**Errors** are always `{"error": {"code", "message", "next_action", "retryable", "details"}}`. Follow `next_action`. Retry only when `retryable` is `true`, and on `429` wait for `Retry-After`.

**Ground rules**

- Never ask for a password or a card number. Sign-in happens in the browser and payment on NubeHost's pay page. The only code you may handle is the order confirmation code NubeHost e-mailed for a purchase the person asked for.
- The agent cannot pay. Every purchase ends with the person opening the pay link (`checkout_url`) and paying it themselves: card, Apple Pay or Google Pay through Stripe, or Mercado Pago. Only the status tools (`get_payment_status`, `get_order_status`, `get_order_status_by_token`) confirm a payment. Never say something is paid or active before one of them does.
- Use the person's own name, e-mail and phone. Never invent contact details or accept the terms of service for them.
- Prices come from live calls and are never remembered or guessed. They are in MXN by default (USD and EUR also exist), with 16% IVA included for Mexican customers.
- Ask before anything that changes a live site (deploy, rollback, WordPress update), and say what changed afterwards.
- Keep credentials (tokens, FTP passwords) in environment variables or the client's secret store. Never print them, commit them or paste them into files that get published.

## Workflow

### 1. Understand the site

Ask only for what changes the choice: the application (`wordpress`, `woocommerce`, `prestashop`, `moodle`, `static`, `php` or `other` for a site on plain web hosting, `email` for e-mail only, `reseller` for hosting to resell, `odoo` for managed Odoo), disk for site and mail, number of mailboxes and databases, extra domains, registered students for Moodle, budget, and billing cycle. NubeHost sizes plans on resources, not on a number of visits: for a busy store or site, ask for more RAM, CPU cores or `entry_processes` (simultaneous PHP requests). Use sensible defaults when the customer doesn't know.

### 2. Recommend

MCP: `recommend_hosting(application="wordpress", storage_gb=5, email_accounts=5)`

REST:

```bash
curl -s https://api.nubehost.cloud/v1/recommendations \
  -H 'Content-Type: application/json' \
  -d '{"application": "wordpress", "storage_gb": 5, "email_accounts": 5}'
```

The answer has `recommended` (plan, cycle, reasons, warnings), `alternatives` and `unmet_requirements`. If `recommended` is null, say so honestly and offer the website instead. To show the whole catalog, use `list_products(currency="MXN", category=None)` or `GET /v1/products?currency=MXN&category=prestashop`. A plan is a fit when its published resources cover the needs. NubeHost promises no visit count.

### 3. Choose the address

- `free_subdomain`: `<name>.misite.mx`, free, live with no DNS work. Good for starting today. Not on plans with `domain_required: true` (the larger Moodle plans, M3–M6): those need `register` or `existing`.
- `register`: a new domain bought with the plan. Check it first with `check_domain` (see the `nubehost-buy-domain` skill). Plans with a `free_domain` in `list_products` include one for the first year on the cycles and extensions it lists.
- `existing`: a domain the customer already owns. After activation they point it at NubeHost (nameservers `ns1.nubehost.cloud` and `ns2.nubehost.cloud`).

One hosting account per domain: a domain that already has NubeHost hosting is refused.

### 4. Quote

MCP: `get_quote(product_id=45, billing_cycle="annually", domain_mode="free_subdomain", domain_name="panaderia-lupita")`

Signed in as one customer but buying for someone else (a person without an account, or another customer)? Add `for_new_customer=true` (REST: `"for_new_customer": true`), so the quote is not tied to the signed-in account. Every quote's `next_action` names the checkout tool for its buyer. `installed_after_payment` lists exactly what NubeHost installs. On WP4 that is WordPress, and the customer installs WooCommerce from WordPress → Plugins (`ecommerce_note`).

REST:

```bash
curl -s https://api.nubehost.cloud/v1/quotes \
  -H 'Content-Type: application/json' \
  -d '{"product_id": 45, "billing_cycle": "annually",
       "domain": {"mode": "free_subdomain", "name": "panaderia-lupita"}}'
```

Show the customer, in their words: plan, address, `total_due_now`, `renewal_total` and its date, domain renewal if any, and the payment methods. A quote is valid for 30 minutes (`expires_at`). **Get an explicit yes before the next step.**

### 5. Check out

Pick the path that matches the person:

| The person | Tool | They get |
| --- | --- | --- |
| Signed in through the MCP client or a bearer token | `create_checkout` | `checkout_url` |
| Has no NubeHost account | `create_new_customer_checkout` (no sign-in) | an account, `checkout.checkout_url` and an `order_access_token` |
| Has an account but is not signed in | `request_order_confirmation`, then `confirm_order` or their click on the e-mailed link | `checkout.checkout.checkout_url` once confirmed |

**Signed in.** MCP: `create_checkout(quote_id, payment_method, idempotency_key)`

REST:

```bash
curl -s https://api.nubehost.cloud/v1/checkouts \
  -H "Authorization: Bearer $NUBEHOST_TOKEN" -H 'Content-Type: application/json' \
  -d '{"quote_id": "<quote_id>", "payment_method": "nhstripe", "idempotency_key": "<new random 16-128 chars>"}'
```

- Pick `payment_method` from the quote's `payment_methods` (currently `nhstripe` for card through Stripe and `mercadopago_1` for Mercado Pago), or ask the customer.
- Make one new `idempotency_key` per purchase. On a network error, send the **same** request with the **same** key: you get the same checkout (`replayed: true`), never a second order.
- The result has `order_id`, `invoice_id`, `amount_due`, `checkout_url` and `human_authorization_required: true`.

**New customer, no account.** Quote without signing in (the public MCP endpoint or REST without a token). Show the person `https://nubehost.mx/tos.html` and `https://nubehost.mx/avisoprivacidad.html` and get their explicit acceptance. Then:

MCP: `create_new_customer_checkout(quote_id, payment_method, idempotency_key, customer, accepts_terms_and_privacy)` with `customer` = their own `first_name`, `last_name`, `email`, `phone` (with country code) and `country` (ISO code, e.g. `MX`), optionally `company` and `language` (`es` or `en`).

```bash
curl -s https://api.nubehost.cloud/v1/new-customer-checkouts -H 'Content-Type: application/json' \
  -d '{"quote_id": "<quote_id>", "payment_method": "nhstripe", "idempotency_key": "<new random 16-128 chars>",
       "customer": {"first_name": "Lucía", "last_name": "Hernández", "email": "lucia@example.com",
                    "phone": "+52 81 1234 5678", "country": "MX"},
       "accepts_terms_and_privacy": true}'
```

Keep the `order_access_token`: `get_order_status_by_token(order_access_token)` follows the order without signing in. `account_exists` means the e-mail already has an account: use the confirmation path below.

**Existing customer, not signed in.** `request_order_confirmation(quote_id, payment_method, email, idempotency_key)` (`POST /v1/order-confirmations`) e-mails the account owner a 6-digit code and a link, valid 30 minutes. Nothing is ordered yet. Either the person tells you the code and you call `confirm_order(confirmation_id, code)`, or they click the link and confirm on NubeHost's page while you poll `get_order_confirmation(confirmation_id)` every 10 seconds. Both give the pay link and an `order_access_token`.

### 6. The customer pays

Give the person the pay link and wait. It opens NubeHost's pay page without a login (card, Apple Pay, Google Pay or Mercado Pago). Do not open it on their behalf or ask for card details.

### 7. Confirm payment and provisioning

Poll every 15 to 30 seconds while they pay, then every minute:

- `get_payment_status(invoice_id)` / `GET /v1/invoices/{invoice_id}/payment`: `unpaid`, then `paid` (`verified_by: "whmcs_invoice"`).
- `get_order_status(order_id)` / `GET /v1/orders/{order_id}`: `provisioning` goes `awaiting_payment` → `in_progress` → `active`.
- Without signing in: `get_order_status_by_token(order_access_token)` / `GET /v1/orders/by-token` (token in the `X-Order-Access-Token` header) shows both.

A sign-in lasts 1 hour. If a status call answers 401 while you wait, ask the person to sign in again (Claude Code: `/mcp` → Authenticate, or in Codex: `codex mcp login nubehost`) and call it again. While the client holds an expired sign-in, every call answers 401, even `get_order_status_by_token`, which needs no sign-in: a new sign-in, or dropping the old one (`codex mcp logout nubehost`), fixes it. Times such as `paid_at` are ISO 8601 with their UTC offset.

When `active`, `services[].site_url` is the live address. WordPress, PrestaShop or Moodle is installed automatically, HTTPS is issued automatically, and the welcome email with the access details reaches the customer. Confirm with `curl -sI <site_url>` (expect `200` or a redirect to the site) before calling it done.

## Errors you will meet

| Code | What to do |
| --- | --- |
| `quote_expired`, `quote_price_changed`, `quote_already_used`, `currency_mismatch` | Get a new quote and show the new total. |
| `unauthenticated` | Have the client run the OAuth sign-in again. |
| `account_exists` | The e-mail already has a NubeHost account. Use `request_order_confirmation`, or have the person sign in. |
| `confirmation_expired`, `confirmation_locked` | The code timed out or was mistyped 5 times. Request a new confirmation. |
| `account_not_linked` | The login is not the owner of exactly one NubeHost account. Send the customer to the client area or registration. |
| `payment_method_unavailable` | Use a method listed in the quote. |
| `too_many_pending_checkouts` | The customer has 3 unpaid agent orders. Pay or cancel those in the client area first. |
| `policy_denied` | The customer's spending policy refuses it. They must buy in the portal. |
| `checkout_state_unknown` | **Do not order again.** Check `list_services` or ask the customer to look in the client area. |
| `order_amount_mismatch` | NubeHost priced it differently and cancelled the order. Get a new quote. |
| `under_review` status | The fraud check flagged the order. There is no payment link. NubeHost staff will contact the customer. |
| `delayed` provisioning | Paid but not active after 30 minutes. Tell the customer to open a ticket: `https://portal.nubehost.cloud/submitticket.php?language=english`. |

## Done when

- The customer approved the exact total before checkout.
- `get_payment_status` says `paid` and `get_order_status` says `active`.
- The site answers over HTTPS at `site_url`.
