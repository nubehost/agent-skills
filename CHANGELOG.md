# Changelog

All notable changes to the NubeHost Agent Skills. Versions follow [Semantic Versioning](https://semver.org/).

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
