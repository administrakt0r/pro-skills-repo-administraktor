# SEO audit checklist

Record evidence (URL + observation) for each check. Mark N/A when irrelevant.

## Fetch basics

```bash
curl -sIL https://example.com            # status, redirect chain, headers
curl -s https://example.com/robots.txt
curl -s https://example.com/sitemap.xml | head -50
curl -s https://example.com | grep -iE '<title|name="description"|rel="canonical"|og:|application/ld\+json|<h1'
```

Compare the raw HTML with the rendered DOM (browser MCP or Lighthouse). If main
content only appears after JS runs, flag a rendering risk.

## Indexing & technical

- [ ] HTTPS everywhere, a single canonical host (www vs apex), HTTP→HTTPS in one hop
- [ ] No redirect chains or loops; 404s return 404 (not soft-404 200s)
- [ ] `robots.txt` exists, doesn't block important paths or assets, lists the sitemap
- [ ] XML sitemap valid, has only canonical 200 URLs, `lastmod` sane
- [ ] Self-referencing canonicals; no conflicting canonical/noindex
- [ ] `hreflang` pairs reciprocal (multi-language only)
- [ ] `site:domain` search gives a rough indexed-page count (label `estimate`)
- [ ] Mobile viewport, tap targets, readable fonts
- [ ] Core Web Vitals / Lighthouse: LCP, INP, CLS, plus heavy JS/images
- [ ] Security headers present (HSTS, CSP basics); mixed content absent

## On-page

- [ ] Unique title per page (roughly 50–60 chars) with the primary keyword
- [ ] Unique meta description (roughly 140–160 chars) with a reason to click
- [ ] One H1; logical H2/H3 order
- [ ] Homepage states plainly what the product is and who it is for
- [ ] Internal links: key pages within 3 clicks, descriptive anchors, no orphans
- [ ] Images: alt text, modern formats, dimensions set
- [ ] No thin, duplicate, or placeholder pages indexed
- [ ] Clean, readable URLs

## Structured data

- [ ] Organization + WebSite (with logo, sameAs profiles)
- [ ] SoftwareApplication / Product / Article / BreadcrumbList / FAQPage as relevant
- [ ] JSON-LD parses; required properties present; matches visible content

## Off-page snapshot

- [ ] `"Brand Name"` and `"domain.tld" -site:domain.tld` searches
- [ ] Presence: GitHub, Product Hunt, HN (hn.algolia.com), Reddit, X, LinkedIn,
      YouTube, AlternativeTo, relevant directories, package registries
- [ ] Profiles use the same name, description, logo, and URL
- [ ] Any backlink or authority metric labelled `estimate` with its source

## AI search readiness

- [ ] Homepage and docs answer "What is X?" in one or two factual sentences
- [ ] Comparison/use-case pages that answer engines can quote
- [ ] AI crawlers not blocked unless that's intended (check `robots.txt`)
- [ ] Optional `llms.txt` summarising key pages
- [ ] Ask an AI assistant / AI search for the core query and note whether the
      product or its competitors are cited

## Measurement setup

- [ ] Google Search Console verified, sitemap submitted
- [ ] Bing Webmaster Tools verified (it also feeds several AI/search products)
- [ ] Analytics installed (privacy-friendly is fine); conversions defined
