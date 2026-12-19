---
name: nubehost-migrate-website
description: Move an existing website, WordPress site, online store or Moodle from another hosting provider to NubeHost with an AI agent. Inventories the current site (files, databases, e-mail, DNS and TTL), orders matching hosting with the customer's approval, then either requests NubeHost's free managed migration or copies a static/PHP site over FTPS, and plans and verifies the DNS cutover with no downtime. Use when the user asks to migrate, move, transfer or switch a website or hosting to another provider, change web host, leave GoDaddy, Hostinger, Bluehost or similar, or copy a site between cPanel accounts.
license: MIT
compatibility: Needs HTTPS access to api.nubehost.cloud, dig and curl. Optional lftp for self-service copies. No NubeHost account is needed to order. A human always pays.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-migrate-website/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Migrate a website to NubeHost

NubeHost's team migrates sites **for free**: files, databases, e-mail accounts, DNS and certificates, checked on a staging copy before the switch, usually in under 24 hours (`https://nubehost.cloud/migration`). For most customers, the best thing an agent can do is prepare that migration well. A self-service copy is an option for simple static or PHP sites.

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

## 1. Inventory the current site (read-only)

```bash
D=example.com
dig +short NS $D; dig +short A $D; dig +short MX $D; dig +short TXT $D
dig $D A +noall +answer          # the number before IN is the TTL in seconds
curl -sSI https://$D | head -5    # server and redirects
curl -sS https://$D | grep -io 'wp-content\|moodle\|generator" content="[^"]*'
```

Write down for the customer: application (WordPress, WooCommerce, Moodle, static, PHP), approximate size of files and database (they can read it in their current panel), number of mailboxes, where DNS is managed today (the NS answer), and where the domain is registered. **Do not log in to the old provider yourself** and do not ask for its passwords in the chat.

## 2. Order the destination

Use `nubehost-buy-hosting` with what you found (`application`, `storage_gb`, `email_accounts`, `databases`, `registered_students`) and `domain_mode="existing"`, since the domain already exists. Get the customer's approval of the quote, check out, and wait for `active`. Ordering first lets the team migrate straight into the right plan.

## 3a. Free managed migration (recommended for WordPress, stores, Moodle and e-mail)

The customer opens the migration request in the client area, signed in: `https://portal.nubehost.cloud/submitticket.php?step=2&deptid=2&language=english`. Draft the ticket text for them:

- Domain, the NubeHost service it goes to (`list_services` shows it), application and version.
- What to move: site, databases, mailboxes (how many), cron jobs, other domains.
- Preferred cutover window and who approves the staging review.
- How the team gets access to the old host. The customer writes the credentials in the ticket form themselves, never through you.

Then follow the ticket in the client area. The team syncs in the background, shows a staging copy for review, and switches DNS only after approval.

## 3b. Self-service copy (static or simple PHP sites)

1. The customer downloads the site files from the old host (their panel's file manager or backup) to their machine, or you work from the site's source repository.
2. Upload to NubeHost with `nubehost-deploy-website`: an archive through `create_deployment` (no FTP account needed), or FTPS as the fallback.
3. Database: the customer exports it from the old host and imports it in NubeHost's phpMyAdmin (`https://nubehost.cloud/kb/cpanel/export-import-database-with-phpmyadmin-cpanel`), then updates the app's config with the new database name, user and password.
4. Preview before DNS changes: request the site with the new server's IP from the welcome e-mail, without touching DNS:

```bash
curl -sS --resolve example.com:443:<NEW_SERVER_IP> https://example.com/ -k | grep -io '<title>[^<]*'
```

(`-k` only here: the certificate is not issued until DNS points to NubeHost.)

## 4. Cut over without downtime

- A day before, if the customer controls the old DNS, lower the TTL of the A and MX records to 300 seconds.
- Make sure the e-mail accounts exist at NubeHost before moving MX, or mail is lost.
- Switch: change the nameservers at the registrar to `ns1.nubehost.cloud` and `ns2.nubehost.cloud` (or only the A record if DNS stays elsewhere).
- Keep the old hosting paid and untouched until everything is verified, for at least a few days.

## 5. Verify

```bash
dig +short NS example.com @8.8.8.8          # NubeHost nameservers
dig +short A example.com @1.1.1.1           # the NubeHost server IP
curl -sSI https://example.com               # 200 with a valid certificate
curl -sS https://example.com | grep -io '<title>[^<]*'
dig +short MX example.com                   # the mail host the welcome e-mail gave
```

Then the customer checks forms, logins, checkout, and sending and receiving one e-mail. SSL is issued automatically once DNS resolves to NubeHost. Allow some hours if a check fails right after the switch.

## Errors

| Symptom | What to do |
| --- | --- |
| Site works on some networks only | DNS still propagating. Recheck in an hour. Do not revert. |
| Certificate warning after the switch | The free certificate is issued after DNS points to NubeHost. See `nubehost-troubleshoot-website` if it persists past a few hours. |
| WordPress redirects to the old address or shows the wrong links | Site URLs in the database still point to the old host. Use the managed migration, or have the customer fix them in WP Toolkit. |
| Mail stopped | MX changed before the mailboxes existed, or MX points to the wrong place. Recreate the mailboxes and check MX. |

## Done when

- The ticket or self-service copy is complete and the customer approved the copy.
- DNS points to NubeHost, the site answers over HTTPS with the right content, and e-mail flows.
- The customer knows when it is safe to cancel the old hosting.
