# Brito Consulting Services LLC — Website

Single-file marketing site for an independent SAP ILM (Information Lifecycle
Management) and data archiving practice.

- **Live URL:** https://www.britoconsulting.workers.dev/
- **Stack:** one `index.html`. No build step, no npm, no framework.
- **External dependencies:** Google Fonts (Archivo, Inter, JetBrains Mono — one
  request) and Chart.js **4.5.0** from cdnjs. Nothing else.
- **Page weight:** about 62 KB (gzip) excluding fonts on first load. The
  headshot, Chart.js, film poster and ambient loop load as the visitor scrolls,
  for about 422 KB in total. The narrated film loads only when played.
- **Accessibility:** every text/background pairing is measured programmatically
  against its rendered background, and all of it meets WCAG AA. The footer
  wordmark is decorative and exempt.
  `prefers-reduced-motion` disables every transform and scroll effect.
- No analytics, no cookies, no third-party trackers.

## Local preview

Double-clicking the file works, but serve it over HTTP for an exact match to
production:

```
python -m http.server 8000     # or:  npx --yes http-server -p 8000
```

Then open http://localhost:8000. `http-server` caches for an hour — append
`?v=2` (incrementing) to force a fresh load after each edit.

## Deploying

Production is the Cloudflare static-assets Worker `www`, connected to this
repository on the `main` branch. The Cloudflare build has no build command,
root `/`, and deploy command `npx wrangler deploy`. `wrangler.jsonc` serves
assets from the repository root. GitHub Pages is also enabled.

Use a branch for edits; merging to `main` starts the production build. Verify
the Cloudflare build is Ready and check the live assets before calling it done.

## Structure

Everything is in `index.html`:

| Where | What |
|---|---|
| `<head>` | Title, meta description, Open Graph / Twitter cards, canonical, inline SVG favicon, fonts |
| `<style>` → `:root` | Every colour, type size, spacing step, radius, shadow and transition. No hardcoded colours exist below this block. |
| `<style>` → rest | Base, components, breakpoints at 640 / 768 / 1024 / 1280, `prefers-reduced-motion` |
| `<body>` | 14 sections, each wrapped in `<!-- ==== SECTION: NAME — START/END ==== -->` markers, holding a static copy of the `CONFIG` text |
| `<script>` → `CONFIG` | All page content as plain data — edit content here, not in the markup |
| `<script>` → below `CONFIG` | Rendering, calculator, nav, FAQ, form, motion |

## Static copy

The section containers in `<body>` hold a copy of the rendered `CONFIG` text, so
crawlers and visitors without JavaScript get the whole page. The script replaces
it on load, so visitors with JavaScript always see `CONFIG`. After editing
`CONFIG`, refresh the copy between the `<!--b-->` and `<!--/b-->` markers with
the maintainer's local `bake.py`, which is not part of this repository.

## Contact form

The form posts to Web3Forms via `fetch()` and renders success and error states
inline — it never redirects off-site. The access key lives in
`CONFIG.web3formsKey`; the hidden `access_key` input in the CONTACT section is a
no-JS fallback that `CONFIG` overwrites on load. To rotate the key, sign in at
web3forms.com and replace the value in `CONFIG`.

The destination address is bound to the key on Web3Forms' side, so it appears
nowhere in this repository or in the rendered page.

---

© Brito Consulting Services LLC. Site content and copy are not licensed for reuse.
