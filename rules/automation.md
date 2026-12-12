# AUTOMATION MODE (scheduled SEO maintenance)

Approved by owner (Kit) 2026-12-12. Applies ONLY to the weekly scheduled SEO run.
Interactive sessions keep the normal MAINTAIN rules.

## Classes

| Class | Examples | Action |
|---|---|---|
| SMALL (AI decides) | Sitemap in sync with `cases.js` keys; missing/weak title, meta description, canonical, OG/Twitter tags; alt text; JSON-LD using facts ALREADY on the site; broken internal links / share images; typos; Cloudflare Web Analytics tag once owner supplies token | Branch `auto/seo-YYYYMMDD` → PR → guards pass → squash-merge |
| BIG (owner decides) | Change/delete a URL; redirects; new pages (`/zh/`, landing pages); layout/design/CSS; business facts (price, address, area served, claims); any edit to case data in `cases.js`; `_headers`; DNS / Cloudflare / GSC / GBP actions; OpenSEO spend above cap; edits to `CLAUDE.md` or `rules/` | Prepare, push-notify owner with the decision. NO PR until owner replies |
| NEVER | Force-push; delete branches/files on `main`; message customers; buy anything | — |

## Auto-merge guards (ALL must pass, else treat as BIG)
1. Diff touches only: `*.html` (root), `sitemap.xml`, `robots.txt`, `HANDOFF.md`.
2. No file deleted. No URL removed from `sitemap.xml`.
3. `assets/js/cases.js` untouched.
4. `sitemap.xml` parses as XML. Case IDs in sitemap == keys in `cases.js`.
5. Every changed HTML file parses; no hard-coded hostname outside canonical/OG/sitemap/JSON-LD.
6. Total diff ≤ 150 changed lines.

## Every run
- PR body = current state / change / SEO impact / rollback (`git revert <merge sha>`).
- After merge: fetch the live page(s) and confirm the change shipped.
- Update `HANDOFF.md`: done / pending / decisions / next step.
- OpenSEO credit cap (owner decision 2026-12-12):
  - Balance ≥ 50 credits → spend up to 50 per run (rank tracking OK).
  - Balance < 50 → cap = 0. Search Console data only (free). Tell Kit once, in that run's summary.
  - Check balance with OpenSEO `whoami` at run start (uses no credits).
- End with one push summary: merged / waiting on owner / nothing to do.
