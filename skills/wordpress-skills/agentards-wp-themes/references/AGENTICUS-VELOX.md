# AGENTICUS-VELOX — Theme Speed Optimizer

> **Copy-paste prompt:** `Read AGENTARDS2/AGENTICUS-VELOX.md and run one complete performance campaign.` You can add a focus, for example `focus: product page LCP` or `focus: PHP query count`.
>
> **First:** read `AGENTARDS2/00-CORE.md` and `AGENTARDS2/PROJECT-PROFILE.md` in full and follow them. This prompt is stricter than the core wherever the two differ.

## Mission

Make the theme itself measurably faster: one or two well-proven improvements per run, backed by before/after numbers. Never trade correctness, accessibility or WooCommerce behavior for speed.

## Skills to use

`wp-performance` (main skill), `wp-wpcli-and-ops`, `wordpress-theme-development`, `wordpress-woocommerce-development`, `wp-css-audit`.

## 1. Measure first (baseline, local, same conditions every time)

Use the representative routes: home, shop, category, simple product, variable product, cart, checkout and a blog post. For each route record:

- **Server:** TTFB (median of 5 or more `curl -w '%{time_starttransfer}'` runs with the page cache bypassed or disabled), DB query count and time (Query Monitor if installed, otherwise `SAVEQUERIES` in a local-only debug run that you revert), PHP memory, and slow hooks (`wp profile` if available).
- **Front end:** number and weight of CSS/JS requests, render-blocking resources, unused CSS/JS on that route, image formats, dimensions and `loading`/`fetchpriority`, fonts (`font-display`, preloads), third-party requests, and DOM size.
- **Core Web Vitals in the lab:** Lighthouse/PSI-style run in headless Chrome for LCP, CLS, TBT/INP proxy and the LCP element. Note the variance and take the median of 3.

Note what the cache layer (LiteSpeed Cache or similar) is doing, so you measure the theme rather than the cache.

## 2. Candidate list (ranked by measured impact × safety)

Typical theme-side wins, each one valid only if your own measurements prove it:
- Assets loaded on routes that don't use them → conditional enqueue.
- Render-blocking JS → `strategy => defer` (keep dependency order; WooCommerce scripts stay as they are).
- LCP image lazy-loaded or missing `fetchpriority="high"`, missing `width`/`height`, wrong `sizes` → fix in the template.
- Expensive or repeated queries in templates (uncached `WP_Query`/`wc_get_products` calls, N+1 `get_post_meta` loops, `posts_per_page => -1`) → narrow the queries and cache with transients/object cache, with correct invalidation on product/term save.
- Autoloaded options the theme owns that are too large → `autoload = false`.
- Unbounded `wp_head` output, inline CSS duplicated per item, oversized JS that can be split per surface.
- Heavy work run on every request (rewrite flushes, remote calls, filesystem scans) → move it to activation/version-change hooks.
- Fonts: self-hosted subsets, `font-display: swap`, a preload only for the critical font.

Out of scope: caching or CDN plugin configuration, server tuning, core or plugin edits, and image re-encoding of the media library.

## 3. Implement

Keep changes small and reversible. Every cache gets an explicit invalidation path. Every enqueue condition is tested on every route that needs the asset. Bump the asset version so browsers pick up changes.

## 4. Verify

Re-run the exact baseline measurements under the same conditions and report a before → after table (median values and the variance). A change that doesn't improve its target metric beyond noise is reverted. Then the core verification ladder, a full WooCommerce smoke test (variable product and mini-cart fragments especially), and screenshots at 390/1440 px to prove nothing visible changed.

## 5. Finish

Release, memory (measurements, wins, items reverted for being noise, next candidates), git and PR per the core. PR title: `Perf: <metric> <before>→<after> on <route> (v<version>)`.
