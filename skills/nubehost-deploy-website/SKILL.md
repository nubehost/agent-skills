---
name: nubehost-deploy-website
description: Deploy a static website or PHP site to NubeHost cPanel hosting from a coding agent such as Claude Code, Codex, Cursor or Gemini CLI, or from CI such as GitHub Actions, without FTP. Builds the site locally, uploads one archive through the NubeHost API, swaps the folder in one step with automatic rollback, then verifies HTTPS, status codes and content on the live URL. Includes a scoped deploy token and a ready GitHub Actions workflow, with FTPS as a fallback. Use when the user asks to deploy, publish, upload, ship or put online a website, landing page, portfolio, HTML/CSS/JS site, React, Vue, Astro, Hugo, Jekyll or Next.js static export, or a PHP app, to shared or cPanel hosting, set up continuous deployment, or roll back a deploy.
license: MIT
compatibility: Needs a terminal with tar (or zip) and curl, and HTTPS access to api.nubehost.cloud. Deploys static sites and PHP. Node.js and Python apps also run on NubeHost hosting (cPanel Setup Node.js App / Setup Python App), but this skill does not deploy them. Needs an active NubeHost hosting account and the customer's sign-in, or a deploy token in CI.
metadata:
  author: NubeHost
  version: "1.3.0"
  homepage: https://nubehost.cloud/skills/nubehost-deploy-website/
  mcp-server: https://api.nubehost.cloud/mcp
  openapi: https://api.nubehost.cloud/openapi.json
---

# Deploy a website to NubeHost

NubeHost hosting is cPanel with PHP, MySQL/MariaDB and free automatic SSL. This skill puts the files of a **static site or PHP application** on a NubeHost account and proves it is live. A Node.js app (Express, Fastify, a Next.js custom server) or a Python app (Flask, Django) also runs on NubeHost hosting, through cPanel → **Setup Node.js App** or **Setup Python App**. This skill does not deploy those: it only writes into the folders a domain serves, and an app's code belongs outside them. Walk the customer through `https://nubehost.cloud/kb/cpanel/deploy-nodejs-python-app-cpanel` instead. Only Docker, a process that must keep running outside web requests (a queue worker, a bot) or root access needs a VPS (`https://nubehost.cloud/web-hosting`, ordered in the browser).

How a deploy works: you pack the build output into one `.tar.gz` or `.zip`, upload it once, and NubeHost's server unpacks it as the account's own user, checks it, and swaps the folder in one step. The previous version is kept (the last three), so `rollback_deployment` undoes a bad deploy in seconds. The customer's contact gets an e-mail after every deploy and rollback. No FTP account and no cPanel password are involved.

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

## 1. Make sure there is hosting

- Signed in: `list_services()` / `GET /v1/services` lists the customer's hosting with `service_id`, `domain` and `status`. Use an `Active` one.
- No hosting yet: for WordPress, PrestaShop or Moodle use `nubehost-buy-hosting`. For a plain static or PHP site the API recommends no plan, so the customer orders a cPanel web hosting plan at `https://nubehost.cloud/web-hosting` in the browser, then you continue here.
- The target folder is `public_html` (the main domain), a folder under it, or another domain's folder in the same account. NubeHost **refuses** a folder that holds WordPress, PrestaShop or Moodle (it would erase the application) or that contains another domain's folder. For a site next to an application, have the customer create a subdomain in cPanel and deploy into its folder.

## 2. Build

Run the project's own build and find the output folder (`dist/`, `build/`, `public/`, `out/`, `_site/`). For a framework, configure a static export (for example `output: 'export'` in Next.js). Check that `index.html` (or `index.php`) is at the top of that folder and that asset paths work from the site root. Leave secrets out of the build: everything in it becomes public.

## 3. Deploy

**Ask the customer first**: the folder's current content is replaced (and kept for rollback).

MCP: `create_deployment(service_id=1234, folder="public_html")`

REST:

```bash
curl -s https://api.nubehost.cloud/v1/deployments \
  -H "Authorization: Bearer $NUBEHOST_TOKEN" -H 'Content-Type: application/json' \
  -d '{"service_id": 1234, "folder": "public_html"}'
```

The answer is a site job with `status: "awaiting_upload"` and `upload` (`url`, `expires_at`, `max_bytes`, `example`). Pack the folder's **contents** (not the folder itself) and upload them once, within 30 minutes:

```bash
tar -czf site.tar.gz -C ./dist .
curl --fail -X PUT -H 'Content-Type: application/octet-stream' --data-binary @site.tar.gz "$UPLOAD_URL"
```

The upload URL is a one-use credential: don't print it in shared logs. Then poll `get_site_job(job_id)` / `GET /v1/site-jobs/{job_id}` every `poll_after_seconds` until `status` is `succeeded` or `failed`. `result` reports `files`, `bytes` and what was carried over.

- Kept automatically when the archive doesn't bring its own: `.well-known/` (certificates), `cgi-bin/` and cPanel's PHP version block in `.htaccess`.
- Limits: 100 MB archive, 500 MB unpacked, 20,000 files, and the account's free disk. No links, absolute paths or `..` entries.
- `failed` changes nothing. `error_code` and `message` say why: `bad_archive` or `unsafe_archive` (repack it), `too_large`, `too_many_files` or `disk_full` (make it smaller or free space), `app_installed` or `contains_other_sites` (choose another folder), `invalid_folder`, and for a rollback `no_release`.

### Roll back

`rollback_deployment(service_id=1234, folder="public_html")` / `POST /v1/deployments/rollback` puts back the version that was live before the last deploy. Running it again swaps forward again.

## 4. Continuous deployment (GitHub Actions)

A signed-in agent creates a token that can **only deploy this folder of this service**:

MCP: `create_deploy_token(service_id=1234, folder="public_html", label="GitHub Actions", expires_in_days=90)`

It is shown once. The customer stores it as the repository secret `NUBEHOST_DEPLOY_TOKEN` and the service id as the variable `NUBEHOST_SERVICE_ID` (repository → Settings → Secrets and variables → Actions). Never write it into the workflow, the chat or the repository. `list_deploy_tokens()` shows the tokens and their last use. `revoke_deploy_token(token_id)` stops one at once.

`.github/workflows/deploy-nubehost.yml`:

```yaml
name: Deploy to NubeHost
on:
  push:
    branches: [main]
  workflow_dispatch:
concurrency: deploy-to-nubehost
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci && npm run build
      - name: Deploy dist/ to NubeHost
        env:
          NUBEHOST_DEPLOY_TOKEN: ${{ secrets.NUBEHOST_DEPLOY_TOKEN }}
          SERVICE_ID: ${{ vars.NUBEHOST_SERVICE_ID }}
          FOLDER: public_html
        run: |
          set -euo pipefail
          api="https://api.nubehost.cloud/v1"
          auth="Authorization: Bearer $NUBEHOST_DEPLOY_TOKEN"
          tar -czf site.tar.gz -C dist .
          job=$(curl -sS --fail-with-body -H "$auth" -H 'Content-Type: application/json' \
            -d "{\"service_id\": $SERVICE_ID, \"folder\": \"$FOLDER\"}" "$api/deployments")
          id=$(jq -r .job_id <<<"$job")
          url=$(jq -r .upload.url <<<"$job")
          curl -sS --fail-with-body -X PUT -H 'Content-Type: application/octet-stream' --data-binary @site.tar.gz "$url" >/dev/null
          for _ in $(seq 1 60); do
            sleep 10
            state=$(curl -sS --fail-with-body -H "$auth" "$api/site-jobs/$id")
            case "$(jq -r .status <<<"$state")" in
              succeeded) jq '{status, result}' <<<"$state"; exit 0 ;;
              failed|expired|unknown) jq '{status, error_code, message}' <<<"$state"; exit 1 ;;
            esac
          done
          echo "The deploy is still running after 10 minutes"; exit 1
```

Adapt the build steps and `dist` to the project (Hugo: `hugo --minify` and `public`). Other CI systems run the same three calls. A deploy token works only for `create_deployment`, `rollback_deployment` and `get_site_job` on its own folder: anything else answers `403`.

## 5. Fallback: FTPS

Use FTPS only when the API path is not available to the customer. Ask them to create an FTP account limited to the site's folder (cPanel → **FTP Accounts**, *Directory* set to the folder, never empty, guide: `https://nubehost.cloud/kb/cpanel/create-ftp-account-cpanel`) and set the values from **Configure FTP Client** in their own terminal:

```bash
export NUBEHOST_FTP_HOST='server name from Configure FTP Client'
export NUBEHOST_FTP_USER='deploy@example.com'
export LFTP_PASSWORD='...'        # lftp reads it with --env-password
lftp -u "$NUBEHOST_FTP_USER" --env-password "$NUBEHOST_FTP_HOST" -e "
  set ftp:ssl-force true; set ftp:ssl-protect-data true; set ssl:verify-certificate true;
  mirror --reverse --dry-run --verbose dist/ ./; bye"
```

Run the same mirror without `--dry-run` once the plan looks right. Never add `--delete` on a folder that holds anything besides the site. A certificate error means you should connect to the server name, not the domain. A public Git repository can also be cloned in cPanel → **Git Version Control** (`https://nubehost.cloud/kb/cpanel/clone-repository-git-version-control-cpanel`).

### PHP sites

Deploy the code the same way. The customer creates the database in cPanel (**MySQL Database Wizard**). Keep its credentials in a config file outside the deployed folder, or in one that the archive never overwrites, and never in the repository. The PHP version is chosen in cPanel → **MultiPHP Manager**.

## 6. Verify on the live URL

```bash
curl -sSI https://example.com/                      # 200 (or 301/302 to the site)
curl -sS https://example.com/ | grep -i '<title>'   # the new site's title, not a placeholder
curl -sSI https://example.com/assets/app.css        # 200 for a real asset path
curl -sSI http://example.com/ | grep -i location    # plain http should redirect to https
```

- `404` on the home page: the archive held the folder instead of its contents (`dist/index.html`). Pack with `-C dist .`.
- Old content: a browser or CDN cache. Retry with `?nocache=1`.
- HTTPS error on a new domain: DNS must point at NubeHost first, then the free certificate follows (`nubehost-troubleshoot-website`).
- Broken after the deploy: `rollback_deployment`, then investigate.

## Errors

| Code | What to do |
| --- | --- |
| `job_in_progress` | Another job runs on that folder. Poll it, then retry. |
| `service_not_active` | The hosting is suspended or pending (`nubehost-manage-hosting`). |
| `upload_expired` | More than 30 minutes passed. Call `create_deployment` again. |
| `archive_too_large` | Over 100 MB. Leave out source maps, videos and node_modules. Serve large media elsewhere. |
| `forbidden` with a deploy token | The token is for another service or folder, or the operation is not a deploy. |
| `rate_limited` | Wait for `Retry-After`. |

## Done when

- The live URL answers over HTTPS with the new content and its assets.
- No credential was printed, committed or pasted into the chat.
- The customer knows how to redeploy (the same commands or the workflow), how to roll back, and how to revoke a deploy token.
