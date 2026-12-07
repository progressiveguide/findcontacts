# Deploy checklist

Target: https://progressiveguide.github.io/findcontacts/

1. Create the repo `progressiveguide.github.io/findcontacts`, or a `findcontacts`
   repo under the `progressiveguide` account. Project path, so every link must be
   root-relative with `/findcontacts/` in front.
2. Upload `index.html`, `404.html`, `robots.txt`, `sitemap.xml`, `llms.txt`,
   `og-cover.png`, `.nojekyll`.
3. `.nojekyll` matters more here than on a custom domain: without it, Jekyll
   rewrites paths and strips files that start with `_`.
4. Settings, Pages: source = Deploy from a branch, branch = `main`, folder = `/`.
5. Leave "Enforce HTTPS" on once the certificate issues, usually within an hour.
6. Because the site is on the `github.io` subdomain, `robots.txt` is served from
   the project root and works. Google checks `progressiveguide.github.io/robots.txt`
   too, which belongs to a different repo, so never rely on host-level rules.
7. Verify Search Console as a URL-prefix property on the exact subpath, not a
   domain property. Domain properties cannot cover a project path.
8. Submit `sitemap.xml` in Search Console, Sitemaps.
9. URL Inspection on the full URL, then Request indexing. Do this once only; a
   second request within days adds nothing.
10. Bing Webmaster Tools: import from Search Console, submit the sitemap, generate
    an IndexNow key at the root and add a GitHub Action that pings the endpoint on
    push to `main`.
11. Add inbound links from any other `progressiveguide` repos, pointing at the full
    subpath. Internal links inside one repo do not create external trust.
12. Monitor weekly: Pages report for Discovered-not-indexed, Enhancements for
    schema errors, Core Web Vitals. Update `dateModified`, the sitemap `lastmod`
    and the verification line together on every content change.
