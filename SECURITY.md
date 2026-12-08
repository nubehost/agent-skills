# Security

## Reporting a vulnerability

Please report security problems privately, not in a public issue:

- GitHub: use **Report a vulnerability** on this repository's *Security* tab (private advisory), or
- NubeHost: open a ticket at https://portal.nubehost.cloud/submitticket.php and mark it as a security report.

Include what you found, how to reproduce it, and its impact. Do not test against other customers' accounts or data, do not place real orders you don't intend to pay, and do not run load or denial-of-service tests.

## What these skills do and don't do

- They are instructions (Markdown). They contain no executable scripts, no telemetry and no credentials.
- They tell agents to call only NubeHost's API (`api.nubehost.cloud`), NubeHost's public websites, and the customer's own site and tools.
- They never ask for passwords, card numbers or one-time codes. Sign-in is OAuth in the customer's browser; payment happens on NubeHost's invoice page; deploy credentials stay in the customer's environment.

## What the API enforces on the server

- Every account operation is limited to the signed-in customer's own records.
- Agents cannot complete payments: payment is confirmed only by NubeHost's billing system from verified payment provider records.
- Checkouts are idempotent and re-priced against the quote; orders go through the same fraud checks as the web cart; customers can be limited by a spending policy.
- Requests are rate-limited and audited.

## Verifying what you install

NubeHost publishes the SHA-256 of every skill in https://nubehost.cloud/.well-known/agent-skills/index.json. A downloaded `SKILL.md` must hash to the `digest` listed there.
