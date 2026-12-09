# NubeHost — Agent-Native Hosting

**Your AI builds it. NubeHost runs it.**

Agent Skills and a remote MCP server that let AI agents (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot and others) find and buy hosting, register domains, launch WordPress, PrestaShop and Moodle, deploy websites without FTP, keep WordPress updated, audit sites and manage existing services at [NubeHost](https://nubehost.cloud), a Mexican hosting company. A person approves every payment.

- Website and skill catalog: https://nubehost.cloud/skills/ (Spanish: https://nubehost.mx/skills/)
- Remote MCP server: `https://api.nubehost.cloud/mcp` (no sign-in to browse, quote and buy for a new customer; the customer's NubeHost login when a tool needs their account). The plugin already includes it.
- REST API: `https://api.nubehost.cloud/v1`, OpenAPI at https://api.nubehost.cloud/openapi.json, docs at https://api.nubehost.cloud/docs
- Discovery index: https://nubehost.cloud/.well-known/agent-skills/index.json

## Skills

| Skill | What it does |
| --- | --- |
| [`nubehost-deploy-website`](skills/nubehost-deploy-website/SKILL.md) | Build a static or PHP site and publish it as one archive through the API (no FTP), with rollback, a scoped deploy token and a GitHub Actions workflow; FTPS as a fallback |
| [`nubehost-buy-hosting`](skills/nubehost-buy-hosting/SKILL.md) | Recommend, quote and order a WordPress, WooCommerce, PrestaShop or Moodle plan, for new or existing customers, then track payment and provisioning |
| [`nubehost-buy-domain`](skills/nubehost-buy-domain/SKILL.md) | Check availability and prices, register a domain with a plan, or point an existing domain at NubeHost |
| [`nubehost-deploy-wordpress`](skills/nubehost-deploy-wordpress/SKILL.md) | Launch WordPress or WooCommerce and build pages through the WordPress REST API |
| [`nubehost-launch-prestashop`](skills/nubehost-launch-prestashop/SKILL.md) | Size and order a PrestaShop plan, then set the store up for Mexico or move an existing one |
| [`nubehost-deploy-moodle`](skills/nubehost-deploy-moodle/SKILL.md) | Size, order and set up Moodle for a school or academy |
| [`nubehost-migrate-website`](skills/nubehost-migrate-website/SKILL.md) | Move a site from another host: inventory, free managed migration or self-service copy, zero-downtime DNS cutover |
| [`nubehost-maintain-wordpress`](skills/nubehost-maintain-wordpress/SKILL.md) | WordPress status, WP Toolkit Smart Update (tested on a copy first) and safe automatic updates |
| [`nubehost-audit-website`](skills/nubehost-audit-website/SKILL.md) | Read-only audit: NubeHost's server-side account check plus public DNS, TLS, header and e-mail checks |
| [`nubehost-setup-email`](skills/nubehost-setup-email/SKILL.md) | Plan mailboxes, configure mail apps, check MX, SPF, DKIM and DMARC, fix mail that lands in spam |
| [`nubehost-backups-restore`](skills/nubehost-backups-restore/SKILL.md) | Find the right JetBackup copy and restore a file, database, mailbox, WordPress site or the whole account |
| [`nubehost-manage-hosting`](skills/nubehost-manage-hosting/SKILL.md) | List services, usage and due dates, and prepare renewal invoices |
| [`nubehost-troubleshoot-website`](skills/nubehost-troubleshoot-website/SKILL.md) | Diagnose DNS, SSL, HTTP 403/500/508, WordPress and account problems with read-only checks |

## Install

**Skills CLI** (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, Windsurf, Cline and [more](https://skills.sh)):

```bash
npx skills add nubehost/agent-skills                                   # choose skills interactively
npx skills add nubehost/agent-skills --skill nubehost-deploy-website   # one skill
```

**Claude Code plugin** (all skills plus the MCP server):

```bash
claude plugin marketplace add nubehost/agent-skills
claude plugin install nubehost@nubehost-agent-skills
```

Then run `/mcp` in Claude Code and choose *Authenticate* for `nubehost` when you want to buy or manage services.

**Gemini CLI extension** (skills, context and the MCP server):

```bash
gemini extensions install https://github.com/nubehost/agent-skills
```

**MCP only**:

```bash
claude mcp add --transport http nubehost https://api.nubehost.cloud/mcp     # Claude Code
codex mcp add nubehost --url https://api.nubehost.cloud/mcp                # Codex (sign in: codex mcp login nubehost)
```

```json
{ "mcpServers": { "nubehost": { "url": "https://api.nubehost.cloud/mcp" } } }
```

That second form works in `~/.cursor/mcp.json` and most other MCP clients. On claude.ai: Settings → Connectors → *Add custom connector* → `https://api.nubehost.cloud/mcp`.

**Copy and paste**: every `SKILL.md` is self-contained. Copy one into your agent's skills folder (for Claude Code, `~/.claude/skills/<name>/SKILL.md`) or paste it into the conversation:

```bash
mkdir -p ~/.claude/skills/nubehost-buy-hosting
curl -fsSL https://nubehost.cloud/skills/nubehost-buy-hosting/SKILL.md -o ~/.claude/skills/nubehost-buy-hosting/SKILL.md
```

## Try it

- "Which NubeHost plan fits a WordPress site with 5 GB of files and 5 mailboxes? Quote it yearly."
- "Set up GitHub Actions so every push to main deploys this site to my NubeHost hosting."
- "Audit my website on NubeHost and tell me what to fix first."
- "Deploy the `dist/` folder of this project to my NubeHost hosting and check it loads over HTTPS."
- "We have 120 students. Set up Moodle on NubeHost and walk me through the first course."
- "Is panaderia-lupita.com.mx available, and what does it cost to renew?"
- "My site shows a certificate warning since I changed DNS. Find out why."

## How purchases work

1. Discovery is anonymous: plans, recommendations, domain checks and exact quotes (prices in MXN by default, USD or EUR on request, 16% IVA included for Mexican customers).
2. Ordering works three ways: for a customer signed in through OAuth in their browser; for a person with no account, whose account is created with the order after they accept the terms; or for an existing customer who confirms with a code NubeHost e-mails to the account owner.
3. The agent gets a pay link (`checkout_url`). **The person pays it themselves** (card, Apple Pay or Google Pay through Stripe, or Mercado Pago), without logging in. Agents never see card data and cannot complete a payment.
4. The agent confirms payment and provisioning only through the status tools. WordPress, PrestaShop or Moodle is installed automatically, and HTTPS is issued automatically.

What agents can buy today: WordPress plans WP1–WP4, PrestaShop plans PS1–PS4 and Moodle plans M1–M2, optionally with a domain registered alongside, or a free `<name>.misite.mx` address. Other products (cPanel web hosting without an application, VPS, reseller, email, domain-only registrations and transfers) are ordered by the customer in the browser, and the skills say so.

## Privacy and safety

- The skills contain no telemetry and send nothing anywhere except to NubeHost's API, the customer's own site and the tools the customer runs.
- Skills never ask for passwords or card numbers; the only code they handle is the order confirmation code NubeHost e-mailed for a purchase the person asked for. Deploy tokens (one folder of one service, revocable), FTP accounts and WordPress application passwords stay in the customer's environment or CI secrets.
- Everything that changes a live site (deploys, rollbacks, WordPress updates) is run by NubeHost's server as the account's own user, after the agent asks the customer, and the account's contact gets an e-mail for every deploy.
- The API enforces customer isolation, spending policies, idempotent checkouts and fraud checks on the server. See [SECURITY.md](SECURITY.md).

## Support and links

- Website: https://nubehost.cloud (English), https://nubehost.mx (Spanish)
- Help center: https://nubehost.cloud/kb/
- Support tickets: https://portal.nubehost.cloud/submitticket.php?language=english
- Issues with the skills themselves: open an issue in this repository.

## License

[MIT](LICENSE). The skills are generated from NubeHost's internal source and published here; pull requests are welcome and are applied upstream.
