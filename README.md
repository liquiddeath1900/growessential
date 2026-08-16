# GrowEssential

Soil-first regenerative agriculture consulting. Static marketing site for growessential.com.

## Stack
- Static HTML, Tailwind CSS (via CDN), vanilla JS
- Hosted on Vercel
- Domain: growessential.com (Porkbun → Vercel)

## Pages
- `/` — home
- `/about` — story + positioning
- `/services` — pricing tiers + add-ons + investor CTA
- `/land-audit` — lead-magnet form (free audit request)
- `/contact` — email + audit form CTA

## Local dev
Just open the HTML files in a browser, or:
```
cd ~/Documents/GrowEssential
python3 -m http.server 8000
# visit http://localhost:8000
```

## Deploy
The live site at growessential.com is served by **GitHub Pages**, not Vercel
(`curl -sI https://growessential.com` → `server: GitHub.com`).

### Note: `vercel.json` is currently inert
`vercel.json` declares clean URLs, redirects, asset caching, and these security
headers:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

GitHub Pages cannot set custom response headers, so **none of them are actually
applied** — verified: the live response carries none of the four. The file is
kept (not deleted) so the config is ready if the domain moves back to Vercel or
another host that honors it. Until then, treat the site as having no
header-level protections and no CSP; that is why the third-party
`@supabase/supabase-js` tag in `playbook.html` is version-pinned with an SRI
`integrity` hash — SRI is the only backstop available.

`cdn.tailwindcss.com` is still loaded unpinned on every page. It cannot take an
SRI hash (the CDN build generates styles at runtime and its bytes vary), so the
real fix is a proper Tailwind build step producing a local, hashable CSS file.

## TODO (v1 polish)
- [ ] Wire `/land-audit` form to a real backend (n8n webhook → Brevo contact + email notification)
- [ ] Replace placeholder favicons with custom GrowEssential branding
- [ ] Add Open Graph image (assets/og.jpg)
- [ ] Add Google Analytics or Plausible
- [ ] Submit sitemap to GSC after launch
- [ ] Add `robots.txt` allowing crawl + sitemap URL

## v2 (later)
Land-audit tool — geo-based plant + invasive recommendation engine. Likely fork [treescape](https://github.com/treescape-io/treescape) instead of building from scratch. See `research/04-data-sources.md` in the site-builder scaffold.
