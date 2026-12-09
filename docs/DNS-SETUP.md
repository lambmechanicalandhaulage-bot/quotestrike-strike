# Putting the website on quotestrike.au

The site lives in `docs/` and is served free by GitHub Pages.

## One-time GitHub steps (2 minutes)

1. Open https://github.com/lambmechanicalandhaulage-bot/quotestrike-strike/settings/pages
2. Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/docs**
   - Save
3. Wait for the first build (about a minute). The site appears at
   `https://lambmechanicalandhaulage-bot.github.io/quotestrike-strike/`
4. Under "Custom domain", enter **quotestrike.au** and save. Leave
   "Enforce HTTPS" until the domain checks pass, then switch it on.

## DNS records (at the registrar where quotestrike.au is held)

Apex domain — four A records:

| Type | Host | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

www subdomain — one CNAME:

| Type | Host | Value |
|------|------|-------|
| CNAME | www | lambmechanicalandhaulage-bot.github.io |

DNS propagation can take from a few minutes to a few hours. GitHub re-checks
the custom domain automatically and shows a green tick when it resolves.

## Updating the site later

Edit `docs/index.html` and push to main. Pages rebuilds automatically.
