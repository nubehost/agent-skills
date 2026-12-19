---
name: nubehost-backups-restore
description: Find and restore backups of a website hosted at NubeHost, with an AI agent guiding the customer through JetBackup in cPanel. Explains what is backed up and for how long, restores one file, a folder, a database, a mailbox or the whole account, restores WordPress from WP Toolkit, downloads a full copy, and protects work before risky changes. Use when the user asks to restore a backup, recover a deleted file, email or database, roll back a hacked or broken site, download a copy of their site, check if they have backups, or how long NubeHost keeps backups.
license: MIT
compatibility: Restores are done by the customer in cPanel (JetBackup, WP Toolkit). Account checks need the customer's NubeHost sign-in through api.nubehost.cloud. curl for the live checks.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-backups-restore/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Backups and restores on NubeHost

NubeHost backs up every hosting account automatically with **JetBackup**: daily copies stored off the server. The customer restores them in cPanel in a few clicks, per file, folder, database, mailbox or the whole account. Paid add-ons keep monthly copies for 3, 6 or 12 months. WordPress sites also have WP Toolkit restore points.

The API does not start restores: a restore overwrites newer data, so the customer chooses the copy and confirms it in cPanel. You find out what is needed, pick the smallest restore that fixes it, guide them, and check the result.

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

## 1. Before anything: what happened and when

Ask what is missing or broken, and **when it was last right**. The copy to restore is the newest one from before that moment. A restore replaces what is there now, so ask whether anything changed since then (orders in a store, posts, e-mails) that must be saved first.

Signed in, check the account:

- `list_services()` → the service, then `audit_service(service_id)` and `get_site_job(job_id)`: the `backups` findings say when the last good copy was made (`nubehost-audit-website`).
- `get_usage(service_id)`: a restore needs free disk. A full account means it can fail halfway.

## 2. Choose the smallest restore

| Need | Where (cPanel) |
| --- | --- |
| One file or folder (deleted or overwritten) | **JetBackup** → *File Backups* → choose the date → select the path → *Restore* (or *Download*) |
| A database (a broken plugin update, deleted products) | **JetBackup** → *Database Backups* → date → *Restore* |
| A mailbox or deleted e-mails | **JetBackup** → *Email Backups* → date → the address → *Restore* |
| A WordPress site to a point before an update | **WP Toolkit** → the site → *Backup / Restore*, or the restore point of the last automatic update (`https://nubehost.cloud/kb/cpanel/how-to-use-wp-toolkit-in-cpanel-to-manage-wordpress`) |
| A WordPress installed with Softaculous | `https://nubehost.cloud/kb/cpanel/restore-wordpress-from-softaculous-backup-cpanel` |
| The whole account (a hacked site, many things broken) | **JetBackup** → *Full Account Backups* → date → *Restore*. Overwrites files, databases and mail. Last resort. |

A file restore puts back the files but not the database, and the other way round. A WordPress or PrestaShop site usually needs both from the **same date**.

A static site published with `create_deployment` has its own quicker undo: `rollback_deployment(service_id, folder)` (`nubehost-deploy-website`).

## 3. Before a risky change

Before a big update, a migration or a theme change, make a copy the customer controls:

- WordPress: WP Toolkit → the site → *Back Up*.
- Anything: JetBackup → *Full Account Backups* → *Download*, or cPanel's **Backup Wizard** (`https://nubehost.cloud/kb/cpanel/download-backup-with-backup-wizard-cpanel`).
- A database alone: phpMyAdmin → *Export*.

## 4. After the restore

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://example.com/
curl -sS https://example.com/ | grep -io '<title>[^<]*'
```

Then the customer checks what was missing: the file, the page, the product, the e-mail. For a hacked site, a restore alone is not enough: change every password (cPanel, WordPress admins, FTP, mailboxes), update WordPress and plugins (`nubehost-maintain-wordpress`), and run `nubehost-audit-website` again.

## When it can't be fixed with a restore

- The copy you need is older than what JetBackup lists: it no longer exists. Say so plainly. For the future, the monthly-retention add-ons keep copies for 3, 6 or 12 months (client area → the service → add-ons).
- The restore fails or the customer prefers not to do it: NubeHost support restores it for them. Draft the ticket at `https://portal.nubehost.cloud/submitticket.php?language=english` with the domain, what to restore (path, database, mailbox), the date of the copy, and whether newer data must be kept.

## Done when

- The customer approved the copy and knew what the restore would overwrite.
- The missing thing is back and the site answers `200` with the right content.
- After a hack, passwords are changed and the audit is clean.
