---
name: nubehost-buy-domain
description: Check whether a domain name is available, see its first-year and renewal price, and register it with NubeHost from an AI agent, with the customer approving the payment. Covers .com, .mx, .com.mx, .org, .net and other TLDs, internationalized names, free .misite.mx subdomains, and pointing a domain the customer already owns at NubeHost nameservers. Use when the user asks to find, check, search, buy, register or price a domain name, needs a web address for a new site, wants a Mexican .mx domain, or asks an agent to register a domain programmatically.
license: MIT
compatibility: Needs HTTPS access to api.nubehost.cloud. MCP (Streamable HTTP) or plain REST. No NubeHost account is needed to buy. A human always pays. dig is useful for DNS checks.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-buy-domain/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Buy or connect a domain with NubeHost

Three ways to give a site an address, from fastest to most permanent:

1. **Free subdomain** `<name>.misite.mx`: free, included with any NubeHost hosting plan, live as soon as the plan is active.
2. **Register a new domain with a hosting plan**: done entirely through this API (one order, one invoice).
3. **Use a domain the customer already owns**: point its nameservers at NubeHost after the plan is active.

Registering a domain **on its own, without hosting**, and **transferring** a domain from another registrar are not available through the API. For those, send the customer to the NubeHost cart, where they finish in the browser: `https://portal.nubehost.cloud/cart.php?a=add&domain=register&language=english` (register) or `https://portal.nubehost.cloud/cart.php?a=add&domain=transfer&language=english` (transfer).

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

## Check availability and price

MCP: `check_domain(domain="panaderia-lupita.com.mx", currency="MXN")`

REST (no sign-in):

```bash
curl -s 'https://api.nubehost.cloud/v1/domains/check?domain=panaderia-lupita.com.mx&currency=MXN'
```

The answer has the normalized name (internationalized names become punycode), `available`, `can_register_here`, `register_price_first_year` and `renewal_price_per_year`. Pass a bare name such as `example.com`: URLs, spaces and invalid labels are rejected before any lookup with `domain_invalid`.

- `available: false` → suggest variations (another TLD, a hyphen, a city or industry word) and check each one. Do not promise a name before checking it.
- `tld_not_sold` → NubeHost doesn't sell that extension. Suggest a TLD it does sell.
- `.mx` second-level names such as `.edu.mx` or `.gob.mx` have extra requirements: `https://nubehost.cloud/mx-domain-requirements`.

Always show the renewal price, not only the first year.

## Register it with a hosting plan

Follow the `nubehost-buy-hosting` skill and quote with `domain_mode="register"`:

MCP: `get_quote(product_id=..., billing_cycle="annually", domain_mode="register", domain_name="panaderia-lupita.com.mx", registration_years=1)`

REST:

```bash
curl -s https://api.nubehost.cloud/v1/quotes -H 'Content-Type: application/json' \
  -d '{"product_id": 38, "billing_cycle": "annually",
       "domain": {"mode": "register", "name": "panaderia-lupita.com.mx", "registration_years": 1}}'
```

The quote has a separate domain line and `domain_renewal_per_year`. Plans with a `free_domain` in `list_products` (the Moodle plans paid annually, for example) include a free .com, .com.mx, .org, .info or .net for the first year: the quote shows it at zero, so read the quote rather than assuming. Then check out the way `nubehost-buy-hosting` describes (signed in, new customer or e-mail confirmation), give the person the pay link, and wait for the status tools to say `paid`. The domain is registered in the customer's name and uses NubeHost nameservers from the start.

## Connect a domain the customer already owns

Quote with `domain_mode="existing"` (the quote says `dns_change_required: true`). After the order is `active`, the customer changes the nameservers at their current registrar to:

```
ns1.nubehost.cloud
ns2.nubehost.cloud
```

You cannot change records at another registrar for them: give exact steps, then verify:

```bash
dig +short NS example.com          # expect ns1.nubehost.cloud and ns2.nubehost.cloud
dig +short A example.com           # expect the hosting server's IP from the welcome e-mail or cPanel
curl -sI https://example.com       # expect 200 or a redirect once DNS and SSL are in place
```

Nameserver changes usually show within a few hours and can take up to 48. The free SSL certificate is issued automatically once the domain resolves to NubeHost. An older `ns1.nubehost.mx` / `ns2.nubehost.mx` pair also works.

## Errors

| Code | What to do |
| --- | --- |
| `domain_invalid` | Send only the name, e.g. `example.com`, no `https://` or path. |
| `domain_unavailable` | Taken. Suggest and check alternatives. |
| `tld_not_sold` | Pick another extension. |
| `upstream_unavailable`, `upstream_timeout` | The registry lookup is down or slow. Retry after a short wait (it is `retryable`). |
| A domain that already has NubeHost hosting is refused in a quote | One hosting account per domain. Manage the existing service instead (`nubehost-manage-hosting`). |

## Done when

- The customer saw the first-year and renewal price and approved them.
- Payment is confirmed by `get_payment_status`, and for an existing domain, `dig NS` shows NubeHost's nameservers and the site answers over HTTPS.
