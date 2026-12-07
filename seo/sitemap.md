Inspect this repository's framework, routing structure, and data/CMS sources, then implement a standard raw XML sitemap served at `/sitemap.xml` (no XSLT stylesheet).

Requirements:

1. Implementation:
   - Use the framework's native sitemap approach (e.g., `app/sitemap.ts` for Next.js App Router, custom endpoint or `@astrojs/sitemap` for Astro, etc.).
   - Resolve the base URL from the project's existing site URL environment variable (fallback to production domain in config).
   - Output valid XML with `<loc>`, `<lastmod>` (ISO 8601 UTC format like `2026-12-06T10:42:57.437Z`), `<changefreq>`, and `<priority>` for every URL.

2. Route Discovery:
   - Automatically include all public static pages.
   - Dynamically fetch all slugs for collections (services, solutions, case studies, blog categories, blog posts, careers, etc.) from the project's CMS, content layer, or database.
   - Exclude non-indexable/utility routes (`/thank-you`, `/api/*`, `/studio/*`, `/admin/*`, 404/error pages, or any route marked `noindex`).

3. Priority & Changefreq Tiers (map to this repo's actual routes):
   - Homepage (`/`): `changefreq: daily`, `priority: 1.0`
   - Core revenue pages (primary `/services/*`, `/solutions/*`): `changefreq: monthly`, `priority: 0.9`
   - Section hubs & case studies (`/services`, `/case-studies/*`): `changefreq: monthly`, `priority: 0.8`
   - Standard info pages (`/about`, `/blog`, `/careers`, `/case-studies`, `/partner-program`, secondary services): `changefreq: monthly`, `priority: 0.7`
   - Blog category/tag pages: `changefreq: weekly`, `priority: 0.65`
   - Individual blog posts: `changefreq: monthly`, `priority: 0.6`
   - Career/job detail pages: `changefreq: monthly`, `priority: 0.5`
   - Utility/legal pages (`/contact`, `/privacy`, `/terms`): `changefreq: monthly`, `priority: 0.3`

4. `lastmod` Handling:
   - For CMS/dynamic items, use their real updated/modified timestamp (`_updatedAt`, `updatedAt`, or `publishedAt`).
   - For static routes, use the git last-commit date or fall back to build time (`new Date().toISOString()`).

5. Verification:
   - Ensure `robots.txt` points to `<baseUrl>/sitemap.xml`.
   - Run the build or dev check and print a sample of the generated XML output so I can verify the structure and URL count.
