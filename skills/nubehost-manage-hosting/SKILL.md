---
name: nubehost-manage-hosting
description: Manage an existing NubeHost hosting account from an AI agent for the signed-in customer. Lists their hosting services, domains, status, billing cycle and next due date, reports disk and bandwidth usage against plan limits, checks orders and invoices, and prepares renewal invoices for the customer to pay. Use when the user asks about their hosting account, services, plan, usage, disk space, bandwidth, renewal, expiration, due date, invoice, unpaid bill or order status, or wants an agent to keep their hosting renewed.
license: MIT
compatibility: Needs HTTPS access to api.nubehost.cloud and the customer's NubeHost sign-in (OAuth through the MCP client, or a bearer token for REST). Paying needs a human.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-manage-hosting/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Manage NubeHost hosting

Everything here acts for the signed-in customer only, and returns only their own records. Another customer's ID answers `not_found`.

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

## What you can do

| Task | MCP tool | REST |
| --- | --- | --- |
| Account, currency, whether it can buy, pending agent checkouts, spending policy | `get_account()` | `GET /v1/account` |
| List hosting services (plan, domain, status, cycle, amount, next due date, `manage_url`) | `list_services()` | `GET /v1/services` |
| Disk and bandwidth used vs. limit, with warnings | `get_usage(service_id)` | `GET /v1/services/{service_id}/usage` |
| Get the renewal invoice to pay | `renew_service(service_id)` | `POST /v1/services/{service_id}/renewal` |
| Check an invoice | `get_payment_status(invoice_id)` | `GET /v1/invoices/{invoice_id}/payment` |
| Check an order and its provisioning | `get_order_status(order_id)` | `GET /v1/orders/{order_id}` |
| Audit an account (security, WordPress, disk, backups, mail, SSL) | `audit_service(service_id)` | `POST /v1/site-jobs/audit` |
| WordPress status and safe updates | `get_wordpress_status(service_id)`, `update_wordpress(service_id)` | `POST /v1/site-jobs/wordpress-status` |
| Publish files without FTP | `create_deployment(service_id, folder)` | `POST /v1/deployments` |
| Follow any of the three above | `get_site_job(job_id)` | `GET /v1/site-jobs/{job_id}` |
| Anything else from cPanel: mailboxes, forwarders, subdomains, DNS records, PHP version, error logs, files (`nubehost-manage-cpanel`) | `search_cpanel_operations(query)`, `run_cpanel_operation(...)` | `GET /v1/cpanel/operations`, `POST /v1/cpanel/calls` |

```bash
curl -s https://api.nubehost.cloud/v1/services -H "Authorization: Bearer $NUBEHOST_TOKEN"
curl -s https://api.nubehost.cloud/v1/services/1234/usage -H "Authorization: Bearer $NUBEHOST_TOKEN"
```

## Account health check

1. `list_services()`. For each `Active` service, note `next_due_date` and the amount.
2. `get_usage(service_id)` for each. Report percentages, not raw numbers, and pass on the `warnings`. `measured_at` is when NubeHost last synced usage (not real time).
3. Summarize in plain words: what renews soon and for how much, what is near its limits, and anything `Suspended` or `Pending`.
4. For a deeper look at one account (security, WordPress versions, backups, e-mail), run `audit_service` (`nubehost-audit-website`).

Near the disk limit: the customer can free space (`https://nubehost.cloud/kb/cpanel/how-to-check-disk-usage-in-cpanel-and-free-up-space-safely`) or move to a bigger plan. Plan changes are done by the customer in the client area from the service's `manage_url` (`https://nubehost.cloud/kb/before-ordering/how-do-i-upgrade-my-plan-to-one-with-a-higher-capacity`). The API does not change plans.

## Renew

`renew_service(service_id)` charges nothing. It returns the renewal invoice: an unpaid one that already exists, or a new one if the service is due. Give the customer its `checkout_url`, then confirm with `get_payment_status(invoice_id)` until `paid`. `nothing_to_renew` means no invoice is due yet. Tell them the `next_due_date`.

Do not set up anything that pays automatically. Automatic card payments are something the customer turns on in the client area, not the agent.

## What this API does not do

Changing plans, cancelling services, editing DNS zones, creating mailboxes (`nubehost-setup-email` guides the customer), restoring backups (`nubehost-backups-restore`), resetting passwords and installing applications on an existing account are done by the customer in the client area or cPanel (open `manage_url`), or by NubeHost support through a ticket (`https://portal.nubehost.cloud/submitticket.php?language=english`). Say so instead of trying workarounds.

## Errors

| Code | What to do |
| --- | --- |
| `unauthenticated` | Sign in again through the MCP client. Tokens last one hour. |
| `account_not_linked` | The login is a sub-user or owns several accounts. Use the account owner's login. |
| `not_found` | Wrong ID, or the record belongs to someone else. List services or orders again. |
| `nothing_to_renew` | Nothing is due. Report the next due date. |
| `rate_limited` | Wait for `Retry-After`. |

## Done when

- The customer has a clear summary of their services, usage and next payments.
- Any renewal invoice they wanted is paid, confirmed by `get_payment_status`.
