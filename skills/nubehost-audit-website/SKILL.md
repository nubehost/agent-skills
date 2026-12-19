---
name: nubehost-audit-website
description: Audit a website hosted on NubeHost from an AI agent with read-only checks. Runs NubeHost's own account check on the server (malware and security, WordPress versions, disk, backups, e-mail sending and authentication, SSL, PHP errors, speed) and combines it with public checks of DNS, HTTPS, security headers and e-mail records, then explains each finding in plain words with the exact fix, worst first. Use when the user asks for a website audit, health check, security check, site review, "is my site OK", SEO or speed basics, why e-mail goes to spam, or a monthly report of their hosting.
license: MIT
compatibility: Needs HTTPS access to api.nubehost.cloud and the customer's NubeHost sign-in for the account check. The public checks need curl, dig and openssl only.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-audit-website/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Audit a NubeHost website

Two halves, both read only:

1. **The account check, on the server.** `audit_service` runs the same check NubeHost runs every night for its monthly site report: security and malware alerts, WordPress versions and pending updates, disk, the latest backup, e-mail sending and SPF/DKIM/DMARC, SSL, PHP errors and Moodle health where it applies.
2. **Public checks from your terminal.** What a visitor, a browser or a mail server sees.

Nothing here changes the site. Fixes are proposed to the customer, and the ones that change something go through the skill that does it.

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

## 1. Run the account check

`list_services()` / `GET /v1/services` → the `Active` service of the site. Then:

MCP: `audit_service(service_id=1234)`

REST:

```bash
curl -s https://api.nubehost.cloud/v1/site-jobs/audit \
  -H "Authorization: Bearer $NUBEHOST_TOKEN" -H 'Content-Type: application/json' \
  -d '{"service_id": 1234}'
```

Poll `get_site_job(job_id)` / `GET /v1/site-jobs/{job_id}` every `poll_after_seconds` (a check takes from seconds to a few minutes). When `status` is `succeeded`, `result` has:

- `overall`: `ok` (nothing to do), `setup` (something is not set up yet), `warn` or `bad`.
- `checked_at`: when the check ran.
- `findings[]`, worst first, each with `section` (security, wordpress, disk, backups, email, ssl, errors, speed, moodle, database…), `severity` (`bad`, `warn`, `tip`), `title` (Spanish), `title_en`, `detail`, `action` and `links` (NubeHost guides or the cPanel screen).

`status: "failed"` with `audit_failed` means the check could not finish. Try again later. The public checks below still work.

## 2. Public checks

```bash
D=example.com
curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' https://$D/
curl -sSI http://$D/ | grep -i '^location'                      # http should redirect to https
echo | openssl s_client -connect $D:443 -servername $D 2>/dev/null | openssl x509 -noout -dates -subject
curl -sSI https://$D/ | grep -i -E 'strict-transport|x-content-type|content-security|referrer-policy|x-frame'
dig +short NS $D; dig +short MX $D
dig +short TXT $D | grep -i spf                                 # one SPF record, ending in ~all or -all
dig +short TXT _dmarc.$D                                         # a DMARC policy
dig +short TXT default._domainkey.$D | head -c 80; echo          # cPanel's DKIM key
curl -sS https://$D/robots.txt | head -5; curl -sSI https://$D/sitemap.xml | head -1
```

## 3. Report

Write one short report the customer can act on:

1. **Verdict in one line** (`overall`, plus anything the public checks found).
2. **What to fix now** (`bad`), then **soon** (`warn`), then **nice to have** (`tip`), each in plain words with its `action` and link. Merge duplicates between the two halves.
3. **What is fine**, briefly. It matters to the customer as much as the problems.

For the fix, hand over to the skill that does it:

| Finding | Skill |
| --- | --- |
| WordPress or plugins out of date, automatic updates off | `nubehost-maintain-wordpress` |
| SPF, DKIM, DMARC, mail going to spam, mailbox full | `nubehost-setup-email` |
| No recent backup, or a restore is needed | `nubehost-backups-restore` |
| Disk almost full, plan limits | `nubehost-manage-hosting` |
| Site down, certificate or HTTP errors | `nubehost-troubleshoot-website` |
| Malware or security alerts (`bad` in security) | Tell the customer at once and open a ticket: `https://portal.nubehost.cloud/submitticket.php?language=english`. Don't try to clean files yourself. |

## Errors

| Code | What to do |
| --- | --- |
| `audit_failed` | The server check didn't finish. Retry in a few minutes. Report the public checks meanwhile. |
| `job_in_progress` | Another job runs on the account. Poll it first. |
| `service_not_active` | Suspended or pending service (`nubehost-manage-hosting`). |
| `not_found` | Wrong `service_id`, or the service belongs to another customer. |
| `rate_limited` | Wait for `Retry-After`. |

## Done when

- The customer has a short report: verdict, what to fix in order, what is fine, with evidence for each point.
- Every `bad` finding has a next step the customer agreed to (a skill run, a cPanel screen, or a ticket).
