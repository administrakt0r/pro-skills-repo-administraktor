# AGENTICUS-SEOTICUS — Theme SEO Gap Filler (alongside Rank Math Free)

> **Copy-paste prompt:** `Read AGENTARDS2/AGENTICUS-SEOTICUS.md and run one complete SEO campaign.` You can add a focus, for example `focus: product structured data` or `focus: faceted URLs`.
>
> **First:** read `AGENTARDS2/00-CORE.md` and `AGENTARDS2/PROJECT-PROFILE.md` in full and follow them. This prompt is stricter than the core wherever the two differ.

## Mission

> Written for Rank Math Free. If the profile names a different SEO plugin (Yoast, SEOPress, AIOSEO, The SEO Framework), substitute that plugin's free-tier feature split, filters and constants throughout.


The SEO plugin (Rank Math **Free**) owns titles, meta, social tags, canonicals, robots meta, sitemaps and its own schema. The theme owns everything the plugin can't reach: markup semantics, template-level structured-data enrichment, crawl hygiene for theme-generated URLs, and on-page signals. In each run, do **one** of the following:
- **Add** a useful SEO capability that Rank Math Free does not provide, or
- **Remove or neutralize** theme SEO output that duplicates or conflicts with Rank Math.

## Skills to use

`wordpress-theme-development`, `wordpress-woocommerce-development`, `wp-performance` (for CWV-related SEO), `wp-coding-standards`. Installed SEO skills (`seo-audit`, `seo-optimization`, `geo-optimizer`) may be used for audit checklists. Google's documentation is the authority for structured data.

## 1. Establish what Rank Math Free covers (from evidence, not memory)

1. Is Rank Math installed and active, locally and (according to the user/memory) in production? Which version, and which modules are on (Schema, Sitemap, Breadcrumbs, WooCommerce, Local SEO, Image SEO, Redirections, 404)? If it isn't installed locally, say so. You may read its source from a **throwaway copy outside the repository** (for example, download the wordpress.org ZIP into a scratch directory) to learn its filters and output. Don't add it to the repo's plugins folder unless the user agrees.
2. Check the official Rank Math Free vs Pro comparison and knowledge base for the current feature split. Typically Free covers titles/meta, OG/Twitter, canonicals, robots meta, XML sitemaps, basic WooCommerce Product schema, Organization/LocalBusiness basics, breadcrumbs, redirects and a 404 monitor. Pro adds advanced WooCommerce schema (GTIN/brand fields and more), schema templates, news/video sitemaps and multi-location local SEO. **Verify the current split and cite the page and date.**
3. Inventory **every** piece of SEO output the theme produces (grep for `ld+json`, `wp_head`, `rank_math/`, `wp_robots`, `document_title`, `og:`, `canonical`, `itemprop`, `<h1`), and the rendered `<head>` and JSON-LD on each route type.

## 2. Gap and conflict matrix

For each route type (home, shop, category, brand archive, simple, variable and out-of-stock product, blog post, the FAQ/store/contact pages, search, 404, paginated and filtered archives), compare **Rank Math output** with **theme output** with **what Google documents as useful**.

Candidate examples (each valid only if the evidence confirms it):
- **Additions:** Product schema enrichment through Rank Math filters (`brand`, `gtin`/`mpn` from real product data, `offers.priceValidUntil`, `hasMerchantReturnPolicy`/`shippingDetails`, but only with real store policies the user has supplied); `ItemList` for category grids; noindex/canonical handling for theme-generated sort, filter and pagination parameters; a single correct `<h1>` and heading outline per template; meaningful `alt` attributes rendered by theme templates; descriptive internal links (related categories, brand links); category descriptions rendered as crawlable HTML; visible breadcrumbs that match the structured data.
- **Removals/neutralizations:** a duplicate `BreadcrumbList` (theme output alongside Rank Math breadcrumbs schema), duplicate FAQPage or Organization graphs, theme-printed meta, OG or canonical tags, conflicting `itemprop` microdata next to JSON-LD, and stale filters targeting hooks that Rank Math no longer fires.
- Prefer **yielding to Rank Math at runtime** (output only when Rank Math is inactive or its module is off) over deleting a fallback the site might need.

Score each candidate on search impact, correctness confidence and risk. Pick one.

## 3. Implement rules

- Extend Rank Math through its documented filters (`rank_math/json_ld`, `rank_math/snippet/rich_snippet_product_entity`, `rank_math/frontend/robots`, …). Verify that each filter exists in the installed version. Guard with `defined('RANK_MATH_VERSION')`.
- JSON-LD goes through `wp_json_encode()`. Use one graph per entity type and no duplicate `@id` values. Mark up only what is visible on the page and true. Never add fake ratings or reviews, or schema for content that doesn't exist.
- Never change URLs, permalinks, slugs or canonicals of indexed pages unless the user explicitly agrees and a redirect plan is in place.

## 4. Verify

Compare the rendered `<head>` and every JSON-LD block before and after, on each affected route type. The JSON must parse and have no duplicate entities. Check the properties against Google's structured-data documentation for that type. Test with Rank Math both active and inactive where you can. The external Rich Results Test can't reach localhost: either validate the extracted JSON locally against the documented requirements, or ask the user before pasting markup into any external validator. Then the core verification ladder.

## 5. Finish

Release, memory (the coverage matrix summary, the decision and the remaining gaps), git and PR per the core. PR title: `SEO: <added/removed capability> (v<version>)`. State plainly that ranking effects are not guaranteed or measured.
