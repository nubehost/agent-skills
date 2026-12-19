---
name: nubehost-setup-email
description: Set up professional e-mail on a domain hosted at NubeHost with an AI agent guiding the customer. Plans the mailboxes, creates them and their forwarders through NubeHost's cPanel gateway (the owner sets each password from an e-mailed link), gives the exact settings for Outlook, Gmail, iPhone and Android, checks MX, SPF, DKIM and DMARC from the terminal, and diagnoses mail that bounces, never arrives or lands in spam. Use when the user asks to create an e-mail account or mailbox, set up business e-mail like info@ or ventas@ their domain, configure Outlook, Gmail, Apple Mail or a phone, fix e-mail going to spam, SPF, DKIM or DMARC records, a full mailbox, or e-mail that stopped working after moving a domain.
license: MIT
compatibility: Needs a terminal with dig (and optionally openssl). The agent creates mailboxes without ever seeing a password, and cPanel e-mails the owner a link to set it. Account data needs the customer's NubeHost sign-in through api.nubehost.cloud.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-setup-email/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Set up e-mail on NubeHost

Every NubeHost hosting plan includes e-mail on the customer's domain: mailboxes, webmail, and IMAP/POP/SMTP for any mail app. You can create mailboxes and forwarders through NubeHost's cPanel gateway (`nubehost-manage-cpanel`). No password goes through the chat: NubeHost creates each mailbox with a password nobody sees, and cPanel e-mails the account owner a link to set it. The API does not read mail. You plan, create, and check from outside that it works.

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

## 1. Plan the mailboxes

Ask who needs an address and for what: people (`ana@`), shared roles (`ventas@`, `facturacion@`), or only forwarding to an address they already read. A forwarder costs no disk. Check the plan's limits and disk before promising mailboxes:

- `list_services()` → the service of the domain, then `get_usage(service_id)` for disk used vs. the limit. Mail counts against the same disk as the site.
- The mailbox limit of the plan is in `list_products()` (`resources`), or in cPanel → **Email Accounts**.

## 2. Create them

Through the cPanel gateway (`nubehost-manage-cpanel`), for each mailbox: `run_cpanel_operation(service_id, "UserManager", "create_user", {"username": "ventas", "domain": "example.com", "real_name": "Ventas", "services.email.quota": "1024"})`. It is a change: show the customer the `summary`, and call `confirm_cpanel_change(call_id)` only after they say yes. Set a quota (MB) so one full inbox can't fill the whole account. cPanel then e-mails the account owner a link to set the mailbox's password. Never ask for a password, and never put one in `params`.

A forwarder: `Email::add_forwarder` with `domain`, `email` (e.g. `info`), `fwdopt: "fwd"` and `fwdemail`. Forwarding outside the customer's own domains needs the owner's approval by e-mail.

The customer can also create them by hand: client area → the service → **cPanel** → **Email Accounts** → *Create* (guide: `https://nubehost.cloud/kb/email/how-to-create-an-email-account`).

Then they test it in **Webmail** (cPanel → Email Accounts → *Check Email*): send one message to an outside address and reply to it.

## 3. Mail apps

| Setting | Value |
| --- | --- |
| User name | the full address, e.g. `ventas@example.com` |
| Incoming (IMAP, recommended) | `mail.example.com`, port 993, SSL/TLS |
| Incoming (POP3) | `mail.example.com`, port 995, SSL/TLS |
| Outgoing (SMTP) | `mail.example.com`, port 465 SSL/TLS (or 587 STARTTLS), authentication on with the same user and password |

If the app warns about the certificate for `mail.example.com`, cPanel → **Email Accounts** → *Connect Devices* shows the server name to use instead. Step-by-step guides:

- Outlook: `https://nubehost.cloud/kb/email/how-to-configure-microsoft-outlook`
- Gmail: `https://nubehost.cloud/kb/email/how-to-configure-my-domain-email-to-use-in-gmail`
- iPhone and iPad: `https://nubehost.cloud/kb/email/how-to-configure-ios-to-receive-webmail-emails`
- Android: `https://nubehost.cloud/kb/email/how-to-configure-android-to-receive-webmail-emails`

## 4. Check DNS: MX, SPF, DKIM, DMARC

```bash
D=example.com
dig +short MX $D                              # where mail for the domain is delivered
dig +short TXT $D | grep -i 'v=spf1'          # exactly ONE SPF record
dig +short TXT default._domainkey.$D          # DKIM public key published by cPanel
dig +short TXT _dmarc.$D                      # DMARC policy
```

- **MX** must point to the mail server NubeHost gave the account (cPanel → **Zone Editor**). If the domain uses Google Workspace or Microsoft 365 instead, the MX points there and mailboxes at NubeHost won't receive mail. Ask which one the customer wants before touching MX (`https://nubehost.cloud/kb/email/change-dns-for-emails-mx-mail-exchange-record`).
- **SPF and DKIM**: cPanel → **Email Deliverability** shows both and repairs them in one click when DNS is at NubeHost (`https://nubehost.cloud/kb/cpanel/check-spf-dkim-email-deliverability-cpanel`). Two SPF records break both. Merge them into one. Never use `+all`.
- **DMARC**: start with monitoring, `v=DMARC1; p=none; rua=mailto:dmarc@example.com`, then move to `p=quarantine` once reports look clean (`https://nubehost.cloud/kb/cpanel/add-dmarc-record-zone-editor-cpanel`).
- DNS hosted elsewhere (Cloudflare, the registrar): the customer copies the records shown in Email Deliverability into that DNS.

`audit_service(service_id)` (`nubehost-audit-website`) also reports SPF, DKIM, DMARC and sending problems from the server's side.

## 5. When mail fails

| Symptom | Check and fix |
| --- | --- |
| Messages land in spam | SPF, DKIM and DMARC above. No links to blacklisted sites. No mass mailing from the hosting account (use a newsletter service). |
| "Mailbox full" bounces | Raise the quota or free space: `https://nubehost.cloud/kb/cpanel/free-email-space-email-disk-usage-cpanel`. |
| Nothing arrives after a domain move | MX still points to the old provider, or the mailboxes were not created at NubeHost before MX moved. |
| Outlook errors 0x800CCC0E or 0x8004210B | Wrong server or port, or SSL off. Recheck the table in step 3. |
| "Rejected: access denied, invalid HELO name" | `https://nubehost.cloud/kb/email/what-it-means-and-how-to-fix-the-message` |
| The app won't sign in | Full address as the user name. Reset the password in cPanel, not in chat. |
| Sending stopped suddenly | NubeHost may have paused a mailbox that was sending spam (stolen password). The customer gets a notice. Change the password and open a ticket. |

## Done when

- Each planned mailbox exists, has a sensible quota, and sent and received a test message.
- MX points where the customer wants, there is one SPF record, DKIM is published, and DMARC is at least `p=none`.
- The customer's apps are set up, and no password went through the chat.
