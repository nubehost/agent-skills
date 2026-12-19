---
name: nubehost-maintain-wordpress
description: Keep WordPress and WooCommerce sites on NubeHost hosting up to date and safe from an AI agent. Lists every WordPress site on the account with its core, plugin and theme updates, runs WP Toolkit Smart Update (the update is tested on a copy and applied only if no page breaks), turns on safe automatic updates with a restore point, and checks the live site afterwards. Use when the user asks to update WordPress, update plugins or themes, patch a vulnerable plugin, keep WordPress secure or maintained, turn on automatic updates, or check which WordPress version a site runs.
license: MIT
compatibility: Needs HTTPS access to api.nubehost.cloud and the customer's NubeHost sign-in (OAuth through the MCP client, or a bearer token for REST). WordPress must be installed through WP Toolkit (NubeHost's WordPress plans are). curl for the live checks.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-maintain-wordpress/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Maintain WordPress on NubeHost

NubeHost runs WordPress through **WP Toolkit** in cPanel. Through the API an agent can read the state of every WordPress site on one of the customer's hosting accounts, update them with **Smart Update**, and switch on **safe automatic updates**. NubeHost's server does the work: you never need the WordPress admin password, SSH or FTP.

Smart Update first makes a copy of the site, updates the copy, compares its pages with the live site, and applies the update to the live site only if no page got worse. If a page breaks, nothing changes and you get the reason.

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

## 1. Find the account

`list_services()` / `GET /v1/services`: pick the `Active` service whose `domain` is the site. One hosting account can hold several WordPress sites. The tools below cover all of them unless you pass `instance_ids`.

## 2. Read the state (read only)

MCP: `get_wordpress_status(service_id=1234)`

REST:

```bash
curl -s https://api.nubehost.cloud/v1/site-jobs/wordpress-status \
  -H "Authorization: Bearer $NUBEHOST_TOKEN" -H 'Content-Type: application/json' \
  -d '{"service_id": 1234}'
```

Every site tool returns a **site job**. Poll `get_site_job(job_id)` / `GET /v1/site-jobs/{job_id}` every `poll_after_seconds` until `status` is `succeeded` or `failed`. The status job takes seconds. Its `result.sites[]` has, per site: `id`, `title`, `url`, `core.version` and `core.update` (the available version, or null), `plugin_updates` and `theme_updates` (slugs), `smart_updates` (whether the plan has Smart Update) and `auto_updates`.

Tell the customer in plain words: which sites are behind, how far (a major WordPress version or only plugins), and whether automatic updates are on.

## 3. Update (ask first)

Updates change the live site. Explain what will be updated, that Smart Update tests it on a copy first, and get a yes. Then:

MCP: `update_wordpress(service_id=1234)` or, for chosen sites, `update_wordpress(service_id=1234, instance_ids=[3])`

REST:

```bash
curl -s https://api.nubehost.cloud/v1/site-jobs/wordpress-update \
  -H "Authorization: Bearer $NUBEHOST_TOKEN" -H 'Content-Type: application/json' \
  -d '{"service_id": 1234, "instance_ids": [3]}'
```

An update takes several minutes per site (the copy, the update, the page comparison). Keep polling `get_site_job`. The result lists each site with `ok` and a short `log`:

- `ok: true`: updated and checked.
- `ok: false`: the live site was **not** changed. The log says why (a page looked different after the update, not enough disk for the copy, a plugin that failed to update). Report it. Don't retry in a loop.
- `status: "failed"` with `wordpress_failed`: no site could be updated, and none was changed.

Then check the live site yourself:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://example.com/
curl -sS https://example.com/ | grep -io '<title>[^<]*'
curl -sS -o /dev/null -w '%{http_code}\n' https://example.com/wp-login.php
```

## 4. Safe automatic updates

MCP: `enable_wordpress_autoupdates(service_id=1234)` / `POST /v1/site-jobs/wordpress-autoupdates`

This turns on WP Toolkit's automatic updates with a restore point before each one and Smart Update where the plan has it, the same rules NubeHost applies to its managed plans. Turning them **off** again is done by the customer in cPanel → **WP Toolkit** (`https://nubehost.cloud/kb/cpanel/how-to-use-wp-toolkit-in-cpanel-to-manage-wordpress`).

## 5. When something is off

- A plugin with a known vulnerability and no update: tell the customer to deactivate or replace it (WP Toolkit → the site → Plugins). Don't edit plugin code.
- Not enough disk for Smart Update's copy: `get_usage(service_id)`, then free space or upgrade (`nubehost-manage-hosting`).
- The site broke after an update made outside Smart Update (in wp-admin): see `nubehost-backups-restore` and `nubehost-troubleshoot-website`.
- For a full security and health picture, run `nubehost-audit-website`.

## Errors

| Code | What to do |
| --- | --- |
| `no_wordpress` | WP Toolkit lists no WordPress on that account. A WordPress installed by hand can be added in WP Toolkit → *Scan*. |
| `wordpress_unavailable` | WP Toolkit didn't answer. Retry later. If it persists, open a ticket. |
| `job_in_progress` | Another job runs on the account. Poll it first. |
| `service_not_active` | The hosting is suspended or pending (`nubehost-manage-hosting`). |
| `rate_limited` | Wait for `Retry-After`. |

## Done when

- The customer knows each site's state and approved what was updated.
- `get_site_job` reports every site `ok`, or the customer knows which one was not updated and why.
- The live site answers `200` with its normal content, and automatic updates are on if the customer wanted them.
