# Lantern Court Films — Website

Static website for **Lantern Court Films**, an Australian drama production
company. Live at **https://lanterncourt.au**. Dark, prestige-cable styling
with inline SVG (logo, lantern motif, project art). No build step. Only
Google Fonts loads externally.

## Stack

- Static HTML, hand-written CSS and JS, all inline per page.
- Inline SVG for logo, lantern motif, project artwork, and team placeholders.
- Google Fonts (preconnected) for typography.
- Netlify Forms for contact and newsletter submissions (no backend).
- Zero build step. Edit HTML, deploy, done.

## Files

| File | Purpose |
|---|---|
| `index.html` | Homepage — hero, slate, capabilities, contact form. |
| `the-associates.html` | Flagship project — *The Associates*. |
| `onus-probandi.html` | Lead short film — *Onus Probandi* (2026), with images. |
| `portfolio.html` | Full slate overview. |
| `previous-works.html` | Archive of prior productions (incl. *Cliff's Edge*, 2023). |
| `studio.html` | About the company. |
| `press-kit.html` | Logos, biographies, key art, contact for press. |
| `investors.html` | Investor materials. |
| `yield.html` | Supplementary page. |
| `the-associates.html` | Flagship project deep page. |
| `thanks.html` | Form submission confirmation (target of Netlify Forms). |
| `404.html` | Custom not-found page. |
| `assets/images/` | Photography and key art for *Onus Probandi* and archive. |
| `netlify.toml` | Netlify config (publish dir + legacy domain redirect). |
| `robots.txt`, `sitemap.xml` | Crawler directives. |

## Deploy

There is no Git in the loop. Deploys are done from this folder via the
Netlify CLI:

```powershell
netlify deploy --prod --dir . --message "short description of change"
```

The folder is already linked to the `lanterncourtau` site on Netlify (see
`netlify/status` or `.netlify/state.json`). Builds typically complete in
under 10 seconds.

If `netlify deploy` reports "no linked project" — usually after a cache wipe
or fresh checkout — re-link with:

```powershell
netlify link --id 0325a5b1-b508-4526-81fb-94c2d268bb4e
```

This site ID is also recorded in `TOOLS.md` under the project map.

## Forms

Contact and newsletter forms are wired to **Netlify Forms**. Both use
`data-netlify="true"`, the honeypot field, and post to `/thanks.html`.
Submissions appear in the Netlify dashboard under **Forms**. No backend
code, no server functions.

## Branding

- Company name: **Lantern Court Films**. Appears in nav, footer, page
  titles, and meta tags.
- Logo: hexagon-with-lantern, inline SVG, used in nav, footer, and
  favicon. To restyle, edit the SVG block (search for the `<svg>` blocks
  containing the lantern path).
- Palette and typography are defined in the `<style>` block at the top of
  `index.html` — copy the variables across to other pages when adding new
  ones.

## Customising

- To rename the company: search across all HTML files for `Lantern Court`
  and `lanterncourt` and replace both.
- To add a project to the slate: duplicate an existing project block in
  `index.html` (or create a dedicated page following the structure of
  `the-associates.html` / `onus-probandi.html`).
- Team entries use generic roles — replace with real names when ready.
- All page content (slate copy, capabilities, biographies) is plain HTML —
  edit directly.

## Conventions

- Inline SVG only. Don't add image files for logos or motifs.
- No build step. Never introduce a bundler, framework, or preprocessor
  here without a deliberate decision.
- `netlify.toml` currently force-redirects `webstreamedia.com.au/*` to
  `lanterncourt.au/:splat`. If we ever need preview subdomains, this
  redirect blocks them — see TOOLS.md "Open / watch".
