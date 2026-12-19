---
name: nubehost-deploy-moodle
description: Launch a Moodle LMS site for a school, academy, university course or company training on NubeHost Moodle hosting from an AI agent. Sizes the plan by registered students, orders it with the customer's approval, waits for the automatic Moodle installation, verifies the site over HTTPS, and guides first setup (site name, language and timezone, categories, courses, users and enrolment, cron). Use when the user asks to set up, host, install, launch or deploy Moodle, an LMS, an online classroom, e-learning or virtual campus, or asks how much Moodle hosting they need for a number of students.
license: MIT
compatibility: Needs HTTPS access to api.nubehost.cloud. MCP (Streamable HTTP) or plain REST with curl. No NubeHost account is needed to order. A human always pays.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-deploy-moodle/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Launch Moodle on NubeHost

NubeHost sells two Moodle plans through the API, both with **Moodle installed automatically after payment**, cPanel and free SSL:

- **M1 Aula**: pilot courses and small groups without mass exams, up to 150 registered students.
- **M2 Academia**: small academies and internal training with moderate daily activity, up to 500 registered students.

Paid annually, both include a free .com, .com.mx, .org, .info or .net domain for the first year. Always read limits and prices from the API: the numbers above can change.

Over 500 students, many simultaneous exams, or heavy video: the API has no plan that fits (`recommended` is null with an `unmet_requirements` entry). Do not squeeze them into M2. Send the customer to `https://nubehost.cloud/moodle-hosting` or a sales ticket (`https://portal.nubehost.cloud/submitticket.php?language=english`) for larger Moodle hosting.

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

```bash
curl -s https://api.nubehost.cloud/v1/recommendations -H 'Content-Type: application/json' \
  -d '{"application": "moodle", "registered_students": 120, "billing_cycle": "annually"}'
```

Ask for **registered** students (accounts that exist), not just those online at once, and whether they take timed quizzes at the same hour. Pass `storage_gb` if they will upload large course files.

## 2. Quote and order

Follow `nubehost-buy-hosting`:

- `get_quote(product_id, billing_cycle="annually", domain_mode=..., domain_name=...)`. A school starting today can use `free_subdomain` (`<name>.misite.mx`) and add its own domain later. With `register` on an annual plan the quote shows whether the domain is free.
- Show `total_due_now`, `renewal_total` and its date. Get an explicit yes.
- Check out as `nubehost-buy-hosting` describes (signed in, new customer or e-mail confirmation), give the person the pay link, and poll the order status until `provisioning` is `active`.

## 3. Verify the installation

```bash
curl -sSI "$SITE_URL"                                         # 200 or 303 to the login page
curl -sS "$SITE_URL/login/index.php" | grep -io '<title>[^<]*'  # the Moodle login page
```

The customer receives a "Moodle Ready" e-mail with the administrator login. Never ask them to paste it to you. Moodle is installed in Mexican Spanish (`es_mx`), with Mexico City time and sender `noreply@<their domain>`. If Moodle is not installed 30 minutes after `active`, open a ticket.

## 4. First setup (the customer does it in Moodle and you guide)

Moodle administration happens in its web interface. Walk the customer through these, in order, using NubeHost's guides:

1. Site name and front page: `https://nubehost.cloud/kb/moodle/change-moodle-site-name-site-home`
2. Language and timezone (change them for a school outside Mexico, or add English): `https://nubehost.cloud/kb/moodle/change-language-timezone-moodle`
3. Course categories, then the first course: `https://nubehost.cloud/kb/moodle/create-course-category-moodle`, `https://nubehost.cloud/kb/moodle/create-first-course-moodle`
4. Users and enrolment, or self-enrolment with a key: `https://nubehost.cloud/kb/moodle/create-user-enrol-course-moodle`, `https://nubehost.cloud/kb/moodle/enable-self-enrolment-key-moodle`
5. Check that cron runs (needed for e-mails, grades and cleanup): `https://nubehost.cloud/kb/moodle/check-moodle-cron-scheduled-tasks`
6. Course backups: `https://nubehost.cloud/kb/moodle/back-up-download-moodle-course`

To automate Moodle itself (create courses or users in bulk), the administrator has to enable Moodle web services and create a token for a dedicated service user. That token belongs only in the customer's environment, and you should explain what it allows before they create it.

## 5. Domain

For the school's own domain, see `nubehost-buy-domain` (nameservers `ns1.nubehost.cloud`, `ns2.nubehost.cloud`). Moodle stores its address in `config.php` (`$CFG->wwwroot`). Changing the domain after setup needs that value updated, so ask NubeHost support to do it with a ticket rather than editing it blind.

## Errors

| Symptom | What to do |
| --- | --- |
| `recommended` is null | More students or load than the agent catalog covers. Offer sales instead of a smaller plan. |
| Slow Moodle | `https://nubehost.cloud/kb/moodle/speed-up-slow-moodle`, and check usage with `get_usage(service_id)`. |
| E-mails from Moodle don't arrive, or grades don't update | Cron is not running. See the cron guide above. |
| `delayed` provisioning | Paid but not active after 30 minutes. Open a ticket. |

## Done when

- The order is `active`, the login page answers over HTTPS, and the customer has signed in as administrator.
- Site name, language, timezone and at least one course are set up, or the customer has the guides to do it.
