# Changelog

All notable changes to the NubeHost Agent Skills. Versions follow [Semantic Versioning](https://semver.org/).

## 1.3.0 — 2026-12-19

- New skill `nubehost-manage-cpanel`: an agent can do what the customer could do in cPanel through NubeHost's cPanel gateway. Four new tools: `search_cpanel_operations`, `run_cpanel_operation`, `confirm_cpanel_change` and `get_cpanel_call`. Reads (error logs, mailboxes, DNS zone, PHP versions, files) run at once. Changes wait for the customer's yes. Deletes, mail leaving the customer's domains, and MX, NS, SPF and DMARC changes wait for the account owner's approval by e-mail.
- Mailboxes are created without any password in the chat: cPanel e-mails the account owner a link to set it.
- `nubehost-setup-email` creates mailboxes and forwarders, `nubehost-troubleshoot-website` reads the site's error log, and `nubehost-manage-hosting` points to the cPanel tools.

## 1.2.3 — 2026-12-13

- Every skill says what to do when the NubeHost MCP server lists no tools or answers "authentication required" on every call: the client holds an expired sign-in; sign in again (`codex mcp login nubehost`) or drop it (`codex mcp logout nubehost`). A new client session is needed only if the tools still don't appear.
- `nubehost-buy-hosting` covers managed Odoo (Starter, Business, Pro): no domain, optional time zone, monthly.

## 1.2.2 — 2026-12-09

- A signed-in agent can still buy for someone else: `get_quote(for_new_customer=true)` makes a quote that is not tied to the signed-in account, and the new-customer and e-mail-confirmation tools are available while signed in.
- Every quote's `next_action` names the checkout tool for its buyer.
- Plans list exactly what is installed after payment (`installed_after_payment`); WP4 notes that WooCommerce is installed by the customer (`ecommerce_note`).
- Times such as `paid_at` are ISO 8601 with their UTC offset; `get_account` returns the account's e-mail.
- `nubehost-buy-hosting` explains that a sign-in lasts 1 hour and how to sign in again while waiting.

## 1.2.1 — 2026-12-09

- Updated skills: `nubehost-audit-website`, `nubehost-backups-restore`, `nubehost-buy-domain`, `nubehost-buy-hosting`, `nubehost-deploy-moodle`, `nubehost-deploy-website`, `nubehost-deploy-wordpress`, `nubehost-launch-prestashop`, `nubehost-maintain-wordpress`, `nubehost-manage-hosting`, `nubehost-migrate-website`, `nubehost-setup-email`, `nubehost-troubleshoot-website`.
- Updated: `README.md`.

## 1.2.0 — 2026-12-08

- One MCP address does everything: `https://api.nubehost.cloud/mcp` now works without signing in (browse, quote, buy for a new customer, e-mail confirmation) and asks for the customer's sign-in only when a tool needs their account. The plugin's MCP server can therefore sell to a person with no NubeHost account. The second address, `/public/mcp`, is gone.
- The whole hosting catalog is for sale through agents: web hosting, e-mail and reseller plans, and Moodle M3–M6 (InterWorx; these need the customer's own domain). `recommend_hosting` accepts `email` and `reseller` and recommends web hosting for static and PHP sites.
- Skills tell the agent to skip adding the MCP server when the plugin is installed.

## 1.1.0 — 2026-12-06

- New skills: `nubehost-launch-prestashop`, `nubehost-maintain-wordpress` (WP Toolkit Smart Update and safe automatic updates), `nubehost-audit-website` (NubeHost's server-side account check plus public checks), `nubehost-setup-email` and `nubehost-backups-restore`.
- `nubehost-deploy-website` publishes through the API without FTP: one archive, an atomic folder swap, `rollback_deployment`, scoped deploy tokens for CI and a GitHub Actions workflow. FTPS stays as a fallback.
- Buying works for people without a NubeHost account (`create_new_customer_checkout`) and for existing customers who are not signed in (e-mail confirmation code). Payment is a pay link that needs no login.
- Plans are sized on resources (disk, RAM, CPU, PHP processes, mailboxes), not on visits; `expected_monthly_visits` is gone from every example. PrestaShop plans PS1–PS4 are in the catalog.
- Page categories: migrate, maintain, e-mail and troubleshoot.

## 1.0.0 — 2026-12-05

First public release.

- Eight skills: `nubehost-deploy-website`, `nubehost-buy-hosting`, `nubehost-buy-domain`, `nubehost-deploy-wordpress`, `nubehost-deploy-moodle`, `nubehost-migrate-website`, `nubehost-manage-hosting`, `nubehost-troubleshoot-website`.
- Claude Code plugin and marketplace (`nubehost@nubehost-agent-skills`) with the remote MCP server `https://api.nubehost.cloud/mcp`.
- Gemini CLI extension manifest.
- Discovery: `https://nubehost.cloud/.well-known/agent-skills/index.json` (Agent Skills Discovery RFC 0.2.0) and `https://nubehost.cloud/.well-known/ard.json`.
