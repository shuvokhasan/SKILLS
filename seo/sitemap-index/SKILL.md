---
name: sitemap-index
description: Build or audit a segmented XML sitemap (master index plus child sitemaps) for a marketing site, generated from the real route registry and CMS. Use for "create sitemap", "fix sitemap", "sitemap index", "hreflang sitemap", or crawl-coverage work on any framework.
---

# Sitemap Index

Goal: every eligible canonical URL appears exactly once, in the correct child sitemap, with truthful metadata. No hardcoded URL lists.

Scope guard: do not create pages, change routes, or change existing crawler policy. Sitemap exclusion does not prevent indexing; report pages that need `noindex` instead of fixing them silently.

## 1. Recon (read the codebase cheaply)

Rules:
- List and grep before reading. Read a file only when a grep hit proves it is relevant, and read only the matching line range.
- Run independent searches in parallel.
- Never read lockfiles, `node_modules`, build output, generated types, or media.
- Stop each step when its question is answered. Write the answer into the inventory (section 2) and do not re-read.
- In a large monorepo, delegate steps 3 and 5 to a search subagent and keep only its conclusions.

Steps, in order:

1. **Stack.** Read the dependency manifest only (`package.json`, `composer.json`, `Gemfile`, `pyproject.toml`) and the framework config file. Answer: framework, router type, render mode, CMS client, i18n library.
2. **Existing work.** `grep -rilE "sitemap|robots" --exclude-dir={node_modules,.next,dist,build,.git} .` Read hits. Extend what exists; do not build a parallel system.
3. **Routes.** List route files without opening them, for example `git ls-files | grep -E "(page|route|index)\.(tsx?|jsx?|astro|vue|svelte|php)$"`. The file tree gives the static routes. Open only dynamic routes, and only the function that lists their params (`generateStaticParams`, `getStaticPaths`, loader, controller).
4. **Canonical convention.** Grep `canonical|metadataBase|trailingSlash|SITE_URL|siteUrl`. Answer: base URL source, trailing slash, casing, `www` or apex.
5. **Content source.** List schema or model filenames. Grep them for `slug|noindex|seo|publishedAt|updatedAt|status|draft|language|locale`. Read only types that map to a route. Answer per type: route pattern, published filter, modified-date field, noindex field, locale field.
6. **Indexing policy.** Grep `noindex|robots` in pages, layouts, middleware and headers config. Read the redirects config.
7. **Locales and markets.** Grep `locales|hreflang|alternates|i18n`. Answer: locale registry location, URL scheme per locale, which translations are complete, and whether hreflang is already emitted in HTML.
8. **Publish hooks.** Grep `revalidate|webhook|on-demand`. Answer: how a CMS publish reaches the site today.

## 2. Inventory

Produce one compact table before writing code. It is the single source for classification and for the coverage check in section 8.

| Route pattern | Source | Segment | Published filter | lastmod field | Locale handling | Eligible |
|---|---|---|---|---|---|---|

Ask the user only about what the code cannot answer, such as whether legal pages or author profiles are meant to be indexed.

## 3. Architecture

`/sitemap.xml` is the master index. It references child sitemaps:

- `/sitemap-global.xml`: commercial and corporate pages.
- `/sitemap-blog.xml`: all editorial content, hubs and indexable author pages.
- `/sitemap-{market}.xml`: one per active market (country or region), only if the site has market-scoped routes. Market hubs, city pages and localized commercial pages go here.

Rules:
- Derive segments and market codes from the route registry. Do not hardcode them.
- Register a child only when it has at least one URL.
- Do not split further by city, service or tag.
- Limit per file: 50,000 URLs and 50 MB uncompressed. On overflow, shard (`sitemap-blog-2.xml`) and list each shard directly in the master index. An index must not reference another index.
- Site with one content type and no markets: a single `/sitemap.xml` urlset is acceptable. State that choice in the report.

## 4. Eligibility

Implement one shared function, `classify(url) -> segment | null`. Every generator and every test calls it. A URL is eligible only when all are true: published, canonical to itself, returns 200, indexable, and public.

Include: homepage; services, solutions, industries, products; case studies; company, contact, partnership and careers pages; open job listings; published articles and valuable editorial hubs; published market and city pages; approved translations; other pages intentionally marked canonical and indexable.

Exclude: drafts, previews, unpublished pages; untranslated fallback routes; redirects, errors, soft 404s; non-canonical URLs; noindex, robots-blocked, private, staging or authenticated pages; URLs with tracking parameters; internal search; duplicate filters; thin taxonomy archives; API routes; thank-you pages; expired jobs; duplicate campaign pages; placeholders; low-value mass-generated location or language variants.

## 5. Multilingual

- Keep existing URLs. Add locales through the locale registry only.
- Language, market and content type are independent attributes. A translated global page stays in the global sitemap, a translated article in the blog sitemap, a translated market page in its market sitemap.
- Include a translation only when it is complete, approved and independently indexable.
- Use valid codes: language, or language-region (`en-AE`, `ar-SA`, `ms-MY`). Never region alone.
- Each alternate set must be reciprocal and self-referencing. Add `x-default` only when a real fallback page exists.
- Link only true equivalents. Do not group unrelated city pages or articles.
- Emit hreflang in one place. If the HTML already carries it, keep it there and verify it. Otherwise use `<xhtml:link rel="alternate">` in the sitemap and declare the `xmlns:xhtml` namespace.

## 6. Technical rules

- `<loc>`: absolute HTTPS URL, identical to the canonical tag and to internal links, including trailing slash and casing.
- `<lastmod>`: W3C datetime of the last meaningful content change, taken from the content source. Omit it when unknown. Never use build time, deploy time or regeneration time.
- Child entry in the index: `<lastmod>` is the newest `lastmod` among its URLs, or omitted.
- Omit `<priority>` and `<changefreq>`. Google ignores both.
- UTF-8, XML-escaped (`& < > " '`), `Content-Type: application/xml`, no XSLT.
- `robots.txt`: add one `Sitemap:` line with the absolute master URL. Leave every other directive unchanged.
- Refresh affected sitemaps on publish, update, unpublish and delete, through the existing revalidation or webhook path. Cache responses.
- On generation failure, serve the last valid sitemap. Never serve an empty or partial file with status 200.

## 7. Implementation

1. Use the framework's native sitemap API if it can produce the named children and the index. If it cannot, use plain route handlers or endpoints that return XML.
2. Build in this order: URL collectors per source, `classify`, child generators, master index, robots line, refresh hook.
3. Fetch only the fields the sitemap needs (slug, locale, modified date, noindex flag). Paginate large collections.
4. Adding a locale or market must require a registry entry only, with no generator change.

## 8. Validation

Run before reporting done, and show the output:

- Each file parses as XML and matches the sitemap schema.
- No URL appears in two children. No duplicate inside a child.
- Coverage: the set of sitemap URLs equals the set of eligible URLs from the inventory. List every difference.
- Sample at least 20 URLs per child against a production-mode build: status 200, no redirect, canonical equals `<loc>`, no `noindex`.
- Every hreflang set is reciprocal and self-referencing, with valid codes.
- `lastmod` values do not change between two consecutive builds with no content change.
- Master index lists only non-empty children, and `robots.txt` references the master.

## 9. Report

Return: stack found, segments and URL count per child, excluded route patterns with reason, pages that need a page-level `noindex`, open questions, and the validation output. Final step for the user: submit the master sitemap in Google Search Console and Bing Webmaster Tools; submit children separately for per-segment monitoring.

Acceptance: all eligible canonical URLs included exactly once; no invalid URLs, no fabricated timestamps, no manually maintained URL lists.
