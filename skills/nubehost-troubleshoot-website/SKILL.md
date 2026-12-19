---
name: nubehost-troubleshoot-website
description: Diagnose why a website hosted on NubeHost (or moving to it) is down, slow or broken, using read-only checks an agent can run from a terminal. Covers DNS and nameservers, SSL/HTTPS certificate errors, HTTP 403, 404, 500, 503 and 508 errors, WordPress white screens and redirect loops, blocked IP addresses, disk quota and suspended accounts, then points to the exact cPanel screen or NubeHost guide that fixes it or drafts a precise support ticket. Use when the user says their website is down, not loading, shows an error, has an SSL or certificate warning, a redirect loop, a domain not pointing to the server, or is very slow.
license: MIT
compatibility: Needs a terminal with curl, dig and openssl. Account checks need the customer's NubeHost sign-in through api.nubehost.cloud (MCP or REST). The public checks need none.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-troubleshoot-website/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Troubleshoot a NubeHost website

Work from the outside in: DNS → network → TLS → HTTP → application → account. Each check below is read-only. Change nothing on the customer's site without telling them what and why, and prefer the cPanel screen or guide that fixes the cause.

You combine public network checks with the customer's account data. Signed in, `audit_service(service_id)` runs NubeHost's own account check on the server (security, WordPress, disk, backups, e-mail sending, SSL). See `nubehost-audit-website`.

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

## 1. DNS

```bash
D=example.com
dig +short NS $D               # NubeHost: ns1.nubehost.cloud / ns2.nubehost.cloud (older ns1/ns2.nubehost.mx also valid)
dig +short A $D; dig +short A www.$D
dig +short A $D @8.8.8.8; dig +short A $D @1.1.1.1   # compare resolvers
whois $D | grep -i -E 'expir|status'                  # expired or on hold?
```

- No answer or other nameservers → the domain doesn't point at NubeHost. Fix at the registrar (`https://nubehost.cloud/kb/web-hosting/domain-points-to-another-server`).
- Resolvers disagree right after a change → propagation. Wait, don't revert.
- Domain expired or `clientHold` → renew it (client area if registered with NubeHost).

## 2. HTTP and TLS

```bash
curl -sS -o /dev/null -w '%{http_code} %{time_total}s %{redirect_url}\n' https://$D/
curl -sSIL https://$D/ | grep -i -E '^(HTTP|location|server)'
echo | openssl s_client -connect $D:443 -servername $D 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

| Result | Likely cause | Fix |
| --- | --- | --- |
| Certificate for another name, or expired | DNS pointed recently. The free certificate isn't issued yet, or the domain doesn't resolve to the account | Check DNS first, then cPanel **SSL/TLS Status** (`https://nubehost.cloud/kb/cpanel/how-to-check-and-force-ssl-in-cpanel-ssl-tls-status`) |
| Redirect loop (`ERR_TOO_MANY_REDIRECTS`) | Duplicate HTTPS redirects (`.htaccess` plus plugin or CDN) or a wrong WordPress URL | Remove one redirect. Check WordPress Address / Site Address |
| `403` | File permissions, a missing index file, or a security rule (ModSecurity) | `https://nubehost.cloud/kb/cpanel/check-modsecurity-cpanel-error-403` |
| `404` on the home page | Files in the wrong folder, or no `index.html`/`index.php` | Check the document root (`nubehost-deploy-website`) |
| `500` | `.htaccess` error, PHP error or version, bad plugin | cPanel **Errors** (`https://nubehost.cloud/kb/cpanel/how-to-review-website-errors-from-cpanel`), `https://nubehost.cloud/kb/web-hosting/how-to-fix-the-internal-server-error-500` |
| `508` or slow and erratic | The account hit its CPU, memory or process limits | cPanel **Resource Usage** (`https://nubehost.cloud/kb/cpanel/check-resource-usage-cpanel-error-508`). Maybe a bigger plan |
| Times out for one person only, works on mobile data | Their IP was blocked by the server firewall after failed logins | `https://nubehost.cloud/kb/troubleshooting/ip-blocking-steps-to-unblock-ip` |
| Suspension page | The account is suspended (often an unpaid invoice) | Step 4 |

## 3. WordPress specifics

```bash
curl -sS https://$D/wp-json/ -o /dev/null -w '%{http_code}\n'
curl -sS https://$D/wp-login.php -o /dev/null -w '%{http_code}\n'
```

- White page or `500` after an update or plugin install: `https://nubehost.cloud/kb/wordpress/how-to-fix-the-500-error-in-wordpress`. The customer can deactivate plugins from cPanel → **WP Toolkit** without wp-admin.
- Wrong or old address in links: WordPress Address / Site Address in **Settings → General**, or WP Toolkit.
- To go back to a working copy, see `nubehost-backups-restore`. Restoring overwrites newer changes: confirm with the customer first.
- A static site that broke right after a deploy: `rollback_deployment(service_id, folder)` puts the previous version back (`nubehost-deploy-website`).

## 4. Account (signed in)

- `list_services()`: is the service `Active`? `Suspended` usually follows an unpaid invoice. `renew_service(service_id)` returns the invoice to pay (see `nubehost-manage-hosting`).
- `audit_service(service_id)`, then `get_site_job(job_id)`: the server-side findings, worst first. Start here when the outside checks look fine.
- A `500` or a blank page: read the site's error log before guessing, with `run_cpanel_operation(service_id, "Stats", "get_site_errors", {"domain": "example.com", "maxlines": 50})`. Read the file it names with `Fileman::get_file_content`, and fix it with `Fileman::save_file_content` once the customer agrees (`nubehost-manage-cpanel`).
- `get_usage(service_id)`: disk at 100% breaks uploads, sessions, e-mail and databases. Free space (`https://nubehost.cloud/kb/cpanel/how-to-check-disk-usage-in-cpanel-and-free-up-space-safely`) or upgrade.

## 5. Escalate with a useful ticket

When the cause is on the server side, or after the checks above don't explain it, draft a ticket for the customer to submit at `https://portal.nubehost.cloud/submitticket.php?language=english` (signed in). Include the domain, the exact URL, the time with timezone, the commands you ran and their output, the HTTP code, what changed recently, and what you already ruled out. Leave out passwords and tokens.

## Done when

- The cause is named with evidence (command output), not a guess.
- The site answers over HTTPS with the expected content, or the customer has a precise fix to apply or a ticket ready to send.
