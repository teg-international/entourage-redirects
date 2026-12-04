# entourage-redirects

A tiny Netlify site that redirects the **bare domains** (without `www`) of all Entourage websites
to their `www` address, with HTTPS, keeping the full path and query string.

Why: the websites run on Cloudflare Pages, which can only serve a bare domain if the DNS moves to Cloudflare.
The DNS of the Entourage domains stays with **LegalMatters** (Openprovider), so the bare domain points here instead.

## Setup (Netlify team "entourage-admin's team", login = GitHub account entourage-admin / support@)
- Netlify project: `entourage-redirects` (this repo must stay **public**: Netlify's free plan can't build
  private repos owned by a GitHub organization. It contains no secrets.)
- **Primary domain:** `redirects.the-entouragegroup.com` – a placeholder. Netlify automatically pairs `www` with a
  bare primary domain, which breaks the certificate when `www` lives on Cloudflare. A subdomain as primary avoids that.
  DNS (the-entouragegroup.com, at LegalMatters): `CNAME redirects → entourage-redirects.netlify.app`
  + `TXT subdomain-owner-verification → 7cde2d416bfac03f59040902a0fc9e50` (Netlify ownership check).
- Every website's bare domain is added under **Other addresses** (domain alias). Never as primary domain.
- Netlify free plan: max. 3 domain changes per hour; each build costs a few credits (300/month).

## Add a website
1. Add two lines to `public/_redirects` (copy the tonilocopizza block) and push to GitHub.
2. Netlify → `entourage-redirects` → Name and address → **Other addresses → + Add an address** → `example.com`.
   Check that no `www.example.com` gets added.
3. Ask LegalMatters to set, for that domain:
   - **A `@` → `75.2.60.5`** (this site)
   - **CNAME `www` → `<project>.pages.dev`** (the website on Cloudflare Pages; remove any old `www` A record first)
   - Never touch MX / SPF / autodiscover / other email records.
4. Netlify issues the HTTPS certificate automatically once the DNS points here.

## Websites
| Bare domain | Redirects to | Website (Cloudflare Pages) |
|---|---|---|
| tonilocopizza.com | https://www.tonilocopizza.com | tonilocopizza.pages.dev |
| maison-coucou.com | https://www.maison-coucou.com | maison-coucou.pages.dev (bare redirect live 2 Dec 2026) |
| dnd-amsterdam.com | https://www.dnd-amsterdam.com | dnd-amsterdam.pages.dev (live Dec 2026) |
| the-entouragegroup.com | https://www.the-entouragegroup.com | the-entouragegroup.pages.dev (live 4 Dec 2026) |
| izakaya-restaurant.com | https://www.izakaya-restaurant.com | izakaya-restaurant.pages.dev (live 4 Dec 2026) |
| mrportersteakhouse.com | https://www.mrportersteakhouse.com | mrportersteakhouse.pages.dev (live 4 Dec 2026) |
| momo-amsterdam.com | https://www.momo-amsterdam.com | momo-amsterdam.pages.dev (live 4 Dec 2026) |
| the-duchess.com | https://www.the-duchess.com | the-duchess.pages.dev (live 4 Dec 2026) |
| the-butcher.com | https://www.the-butcher.com | the-butcher.pages.dev (live 4 Dec 2026) |
| shirkhan.com | https://www.shirkhan.com | shirkhan.pages.dev (not active yet) |
