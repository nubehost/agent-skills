---
name: nubehost-launch-prestashop
description: Launch a PrestaShop online store on NubeHost PrestaShop hosting from an AI agent. Sizes and orders a PrestaShop plan (PrestaShop 9 installed automatically after payment), checks the store over HTTPS, then guides the first setup for Mexico (localization, currency, taxes, shipping, payment modules, products) and the move of an existing store. Use when the user asks to create, open, launch, host or migrate a PrestaShop store or online shop, compares PrestaShop with WooCommerce, or wants PrestaShop hosting in Mexico.
license: MIT
compatibility: Needs HTTPS access to api.nubehost.cloud. MCP (Streamable HTTP) or plain REST with curl. No NubeHost account is needed to order. A human always pays.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-launch-prestashop/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Launch a PrestaShop store on NubeHost

NubeHost's PrestaShop plans (PS1 to PS4) come with **PrestaShop 9 installed automatically after payment**, on PHP tuned for PrestaShop, with free SSL, daily JetBackup backups, and free installation and migration. Read names, resources and prices from the API, not from memory: they come from the same data as `https://nubehost.cloud/prestashop-hosting`.

PrestaShop or WooCommerce? PrestaShop suits a catalog-first store that wants a dedicated e-commerce back office. WooCommerce suits a store that is part of a WordPress site with a blog and pages (`nubehost-deploy-wordpress`). If the customer already runs one of them, stay with it.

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

## 1. Size the plan

MCP: `recommend_hosting(application="prestashop", storage_gb=10, email_accounts=5)`

REST:

```bash
curl -s https://api.nubehost.cloud/v1/recommendations -H 'Content-Type: application/json' \
  -d '{"application": "prestashop", "storage_gb": 10, "email_accounts": 5}'
```

Ask about the catalog (number of products and photos drive disk), mailboxes, and how busy the store gets at its peak (more RAM, CPU cores and `entry_processes` for sales and campaigns). `list_products(category="prestashop")` shows all four plans side by side.

## 2. Quote and order

Follow `nubehost-buy-hosting`: `get_quote` (a store can start on `<name>.misite.mx` and add its domain later), show `total_due_now` and the renewal, get an explicit yes, check out (signed in, new customer or e-mail confirmation), give the person the pay link, and poll the order until `provisioning` is `active`.

## 3. Check the store

```bash
curl -sSI "$SITE_URL"                                     # 200
curl -sS "$SITE_URL" | grep -io '<title>[^<]*'            # the store's name
```

The customer receives a "PrestaShop Ready" e-mail with the back-office link: a folder with a random name (never `/admin`), which keeps bots away. They sign in with their own e-mail. Never ask them to paste the password or the back-office address into the chat. If the store is not installed 30 minutes after `active`, open a ticket.

## 4. First setup in the back office (the customer does it and you guide)

1. **Localization**: *International → Localization* → import the **Mexico** pack (currency MXN, IVA taxes, states, units). The store installs in English. The pack and *Languages* switch it to Spanish.
2. **Store details**: *Shop Parameters → Contact* (name, address, e-mail, phone) and *Shop Parameters → General* (enable SSL everywhere).
3. **Payments**: *Payment → Payment Methods*. Mercado Pago, PayPal and Stripe have official modules. The customer creates their own accounts and pastes the keys into the module, never into the chat.
4. **Shipping**: *Shipping → Carriers*, with zones and price ranges.
5. **Products**: *Catalog → Products*, or a CSV import (*Advanced Parameters → Import*) for a large catalog.
6. **E-mail**: create `ventas@` and the store's sender in cPanel (`nubehost-setup-email`), and set it in *Advanced Parameters → E-mail*.
7. Place a test order end to end before announcing the store.

The Softaculous guide covers the installer's own screens: `https://nubehost.cloud/kb/cpanel/install-prestashop-with-softaculous-cpanel`.

## 5. Moving an existing store

NubeHost migrates PrestaShop stores for free (files, database, mailboxes, SSL, checked on a staging copy before the switch): follow `nubehost-migrate-website`, ordering the PS plan first. Keep the old store in maintenance mode during the final sync so no order is lost.

## Afterwards

- Backups and restore points: `nubehost-backups-restore`. Make a copy before every module or PrestaShop update.
- Health and security: `nubehost-audit-website`.
- Do not deploy files with `create_deployment` into the store's folder: NubeHost refuses it, because it would erase PrestaShop. Use the back office, or a separate subdomain for static pages.

## Errors

| Symptom | What to do |
| --- | --- |
| `recommended` is null | The needs exceed the PS plans. Offer a VPS through sales: `https://portal.nubehost.cloud/submitticket.php?language=english`. |
| `500` after installing a module | Disable it in the back office (*Modules → Module Manager*), or ask support. See `nubehost-troubleshoot-website`. |
| Prices without IVA, or the wrong currency | The Mexico localization pack is missing, or the tax rules aren't applied. Repeat step 4.1. |
| Order e-mails never arrive | Sender mailbox and SPF/DKIM (`nubehost-setup-email`). |
| `delayed` provisioning | Paid but not active after 30 minutes. Open a ticket. |

## Done when

- The order is `active` and the store answers over HTTPS.
- The customer has signed in to the back office, imported the Mexico pack, set up a payment and a carrier, and placed a test order, or has the guide to do it.
