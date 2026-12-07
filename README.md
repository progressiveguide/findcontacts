# Progressive Guide — findcontacts

Independent reference page covering Progressive insurance bill payment methods.
Live at https://progressiveguide.github.io/findcontacts/

Not affiliated with Progressive Casualty Insurance Company. No tracking, no
frameworks, no build step — hand-written HTML deployed straight from `main`.

## Structure

    .
    ├── .nojekyll              Jekyll build off
    ├── robots.txt             crawl rules, sitemap pointer
    ├── sitemap-index.xml      points at findcontacts/sitemap.xml
    ├── 404.html               site-wide error page, must stay at root
    ├── DEPLOY.md              deploy runbook and QA gate
    ├── LICENSE
    └── findcontacts/
        ├── index.html         the page
        ├── og-cover.png       social card, 1200x630
        ├── favicon.svg
        ├── sitemap.xml
        └── llms.txt

`404.html`, `robots.txt` and `sitemap-index.xml` only work from the repo root.
Do not move them into subfolders.

## Local preview

    python3 -m http.server 8000
    # http://localhost:8000/findcontacts/

Absolute paths (`/findcontacts/...`) mean you must serve from the repo root, not
from inside `findcontacts/`.

## Editing rules

- The phone number appears in six places: answer block, fastest-path callout,
  phone section, FAQ, footer, JSON-LD `ContactPoint`. Change all six together.
- Any content change updates three dates in the same commit: `dateModified`,
  sitemap `lastmod`, and the "Verified against progressive.com" line.
- Heading order is strict: one `h1`, no skipped levels.
- Schema values must match visible text. Adding a fact to JSON-LD without adding
  it to the page is a validation error.

## Before pushing

Run section 10 of [DEPLOY.md](DEPLOY.md). Dial the number and confirm the IVR
answers. A page with a dead number loses the call CTA and any AI citation.

## License

Code (HTML, CSS, JSON-LD): MIT — see [LICENSE](LICENSE).
Prose: CC BY 4.0, attribution to Progressive Guide.

## Contact

Open an issue. Billing questions are answered by phone, not here.
