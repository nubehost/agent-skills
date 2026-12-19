---
name: nubehost-deploy-wordpress
description: Launch a WordPress or WooCommerce site on NubeHost managed WordPress hosting from an AI agent. Sizes and orders the right WordPress plan, waits for the automatic WordPress installation, then sets up pages, posts, menus and settings through the WordPress REST API with an application password, and verifies the site over HTTPS. Use when the user asks to create, launch, set up, host or deploy a WordPress site, blog, business website or WooCommerce online store, or to publish WordPress content from an agent.
license: MIT
compatibility: Needs HTTPS access to api.nubehost.cloud and to the new site. MCP or REST for ordering. Curl or any HTTP client for the WordPress REST API. No NubeHost account is needed to order. A human always pays. Updates and audits afterwards need the customer's sign-in.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-deploy-wordpress/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Launch WordPress on NubeHost

NubeHost's WordPress plans (WP1 Micro-Sitio, WP2 Blog, WP3 Negocio, WP4 WooCommerce) come with WordPress **installed automatically after payment**, free SSL and WP Toolkit in cPanel. You order the plan, wait until it is active, then build the site through WordPress itself.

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

## 1. Pick and order the plan

Use the `nubehost-buy-hosting` workflow with `application="wordpress"` (or `"woocommerce"` for a store, which steers to the plans marked `ecommerce_ready`, WP3 and WP4):

```bash
curl -s https://api.nubehost.cloud/v1/recommendations -H 'Content-Type: application/json' \
  -d '{"application": "woocommerce", "storage_gb": 10, "email_accounts": 5}'
```

A store's load is sized on resources (disk, RAM, CPU, `entry_processes`), not on visits. Quote it (`get_quote`), get the person's approval of the exact total and renewal, check out as `nubehost-buy-hosting` describes (signed in, new customer or e-mail confirmation), hand over the pay link, and poll the order status until `provisioning` is `active`. The `services[].site_url` in that answer is the site.

## 2. Confirm WordPress is up

```bash
curl -sSI "$SITE_URL"                                  # 200
curl -sS "$SITE_URL/wp-json/" | head -c 300            # JSON with "name" and "namespaces": the REST API answers
```

WordPress is installed in Mexican Spanish (`es_MX`). If the customer wants another language: **Settings → General → Site Language** in wp-admin.

The customer receives a "WordPress Ready" e-mail with the administrator login and can also open wp-admin with one click from cPanel → **WP Toolkit** (`https://nubehost.cloud/kb/cpanel/how-to-use-wp-toolkit-in-cpanel-to-manage-wordpress`).

## 3. Get an application password (no admin password in the chat)

Ask the customer to create one in wp-admin → **Users → Profile → Application Passwords**, name it after the agent, and set it in their terminal:

```bash
export WP_URL="https://example.com"
export WP_USER="their-wordpress-username"
export WP_APP_PASSWORD="xxxx xxxx xxxx xxxx xxxx xxxx"
```

It can be revoked at any time from the same screen. Application passwords require HTTPS, which NubeHost issues automatically.

## 4. Build the site through the REST API

```bash
# Who am I? (checks the credentials)
curl -sS -u "$WP_USER:$WP_APP_PASSWORD" "$WP_URL/wp-json/wp/v2/users/me?context=edit" | head -c 300

# Create a page
curl -sS -u "$WP_USER:$WP_APP_PASSWORD" "$WP_URL/wp-json/wp/v2/pages" \
  -H 'Content-Type: application/json' \
  -d '{"title": "About us", "content": "<!-- wp:paragraph --><p>...</p><!-- /wp:paragraph -->", "status": "draft"}'

# Site title and tagline, static front page
curl -sS -u "$WP_USER:$WP_APP_PASSWORD" "$WP_URL/wp-json/wp/v2/settings" \
  -H 'Content-Type: application/json' \
  -d '{"title": "Panadería Lupita", "description": "Pan artesanal en Monterrey", "show_on_front": "page", "page_on_front": 12}'
```

- Create content as `draft`, show it to the customer, then publish (`"status": "publish"`).
- Media: `POST /wp-json/wp/v2/media` with `Content-Disposition: attachment; filename=photo.jpg` and the file as the body.
- Plugins and themes: `GET /wp-json/wp/v2/plugins` lists them. Installing from WordPress.org through the API (`POST /wp-json/wp/v2/plugins` with `{"slug": "woocommerce", "status": "active"}`) works only for an administrator and when the server allows it. If it is refused, have the customer install from **Plugins → Add New** or WP Toolkit.
- WooCommerce: once active, the customer finishes the setup wizard (store address, currency, payment provider). Products can then be created through `/wp-json/wc/v3/products` with WooCommerce REST keys the customer generates (WooCommerce → Settings → Advanced → REST API).

## 5. Domain and HTTPS

A plan started on `<name>.misite.mx` works immediately. For the customer's own domain, see `nubehost-buy-domain` (nameservers `ns1.nubehost.cloud`, `ns2.nubehost.cloud`). After the domain moves, update **Settings → General → WordPress Address and Site Address** only if WordPress did not already switch. If the site breaks after a URL change, see `nubehost-troubleshoot-website`.

## Errors

| Symptom | Cause and fix |
| --- | --- |
| `401` with `rest_not_logged_in` or `incorrect_password` | Wrong user or application password, or it was revoked. Ask for a new one. |
| `403` `rest_cannot_create` | The user is not an editor or administrator. |
| `/wp-json/` returns HTML or `404` | Permalinks are off. Visit **Settings → Permalinks** and save once, or use `?rest_route=/wp/v2/pages`. |
| `403` from the server (not WordPress JSON) | A security rule blocked the request. See `nubehost-troubleshoot-website` (ModSecurity, blocked IP). |
| Order `delayed` or WordPress not installed after 30 minutes of `active` | Open a ticket: `https://portal.nubehost.cloud/submitticket.php?language=english`. |

## Done when

- `get_order_status` is `active` and `/wp-json/` answers.
- The pages the customer approved are published and load over HTTPS.
- The application password is stored only on the customer's machine and they know how to revoke it.
- For later updates, audits and safe automatic updates, see `nubehost-maintain-wordpress`.
