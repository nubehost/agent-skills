# NubeHost

This extension connects you to NubeHost, a Mexican hosting company, through the `nubehost` MCP server and the NubeHost skills in `skills/`.

- Use the skills for hosting tasks: buying hosting or a domain, deploying a website without FTP, launching WordPress, PrestaShop or Moodle, migrating a site, keeping WordPress updated, auditing a site, setting up e-mail, restoring backups, managing services, and troubleshooting a site.
- Discovery tools (`list_products`, `recommend_hosting`, `check_domain`, `get_quote`) and purchases for people without an account need no sign-in. Everything about an existing account acts for the signed-in customer: authenticate the `nubehost` server with `/mcp auth nubehost` when needed.
- Always show the customer the exact quote before ordering. The person pays the pay link themselves; you cannot pay, and you confirm payment only through the status tools.
- Ask before deploying, rolling back or updating WordPress, and say what changed afterwards.
- Never ask for passwords or card numbers.
