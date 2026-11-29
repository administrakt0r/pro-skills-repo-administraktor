---
name: seo-marketing-strategy
description: >-
  Use when the user wants a full SEO audit plus a visibility and growth strategy for the project in the current codebase: finds the production domain, audits the live site, researches big and small competitors and how they got their traffic and backlinks, then writes MARKETINGSTRATEGY-OPUS.md with an article plan, real submission and posting targets, a weekly hands-on plan for the owner, and safe paid-help (Fiverr/Upwork-style) gigs. Triggers on "marketing strategy", "SEO strategy", "how do I get visibility / traffic / backlinks", "promote my project", "competitor SEO". Not for fixing site code (use seo-optimization), Core Web Vitals work (use seo-web-performance), or writing a single article (use content-marketing).
---

# SEO & Marketing Strategy

Turn "I built it, nobody visits" into an evidence-backed, project-specific plan.
The deliverable is one file at the repo root: **`MARKETINGSTRATEGY-OPUS.md`**.

The skill works on any stack. It does not change site code unless the user asks;
it writes a strategy the user (and anyone they hire) can execute.

## Ground rules

- **Evidence or label.** Every claim about the site or a competitor cites the URL
  and what was observed. Numbers you cannot measure (traffic, DA, backlink
  counts) are labelled `estimate` with the method used. Never invent directories,
  URLs, prices, or metrics.
- **Verify every venue live.** Launch sites and directories die or go paid often.
  Before listing one, fetch it and confirm it exists, accepts submissions, and
  what it costs today. Drop dead ones. Seed lists in `references/` are starting
  points, not facts.
- **Specific beats generic.** "Write blog posts" is useless. "Write *X vs Y for
  Z use case* targeting `x alternative`, because competitor C ranks with a thin
  page" is the bar.
- **White-hat only.** Google's spam policies treat paid links that pass ranking
  credit as link spam. Never recommend buying backlinks, PBNs, link farms, bulk
  "DA 90+ backlink" gigs, automated comment/forum spam, or fake reviews. Paid
  help is for labour (writing, outreach, design, manual submissions), not links.
- **Privacy.** Read only the repo's tracked files. Do not read or print `.env`
  values, secrets, or tokens; use `.env.example`-style files only for variable
  names and hostnames. Do not put the owner's personal data in outreach drafts
  unless they supply it.
- **Ask, don't guess.** If the domain or audience is unclear, ask (see Phase 1).

## Phase 1: Find the production domain

Search in this order and stop at the first confident hit. Record the source.

1. `package.json` `homepage`; README links, badges, "Live demo"/"Website" lines
2. `CNAME`, `public/CNAME`, `static/CNAME`
3. Site config: `site` / `url` / `baseURL` / `metadataBase` / `siteUrl` in
   astro, next, nuxt, gatsby, hugo, jekyll (`_config.yml`), docusaurus, vitepress,
   mkdocs, sveltekit, remix configs
4. `robots.txt` (`Sitemap:` line), `sitemap*.xml`, canonical / `og:url` tags in
   source or built HTML
5. Deploy config: `vercel.json`, `netlify.toml`, `wrangler.toml`/`wrangler.json*`
   (`routes`, `custom_domain`), `fly.toml`, `app.yaml`, `Dockerfile`, CI workflow
   deploy steps, `.env.example` hostnames
6. Store/app manifests: `manifest.json`, `app.json`, `pubspec.yaml`, Play/App
   Store links, browser-extension store links, PyPI/npm/crates metadata
7. Git remote → hosting metadata, e.g. `gh repo view --json homepageUrl,description`

Then verify: fetch the candidate and confirm it serves this project (title,
copy, or product name match). Ignore `localhost`, staging/preview hosts
(`*.vercel.app` previews, `staging.`, `dev.`) unless it is the only public URL.

**Stop and ask the user** when: no candidate, several conflicting candidates,
or the live site does not match the repo. In the same question, ask only for
what you could not infer:
- target audience and country/language
- business model (free/OSS, SaaS, paid app, ads, services, lead gen)
- realistic hours per week for marketing, and monthly budget for paid help (can be 0)
- existing accounts (Search Console, X, Reddit, LinkedIn, Product Hunt, newsletter)

If the project has no live site at all (library, CLI), treat the repo page and
package registry page as the "domain" and adapt the plan (README SEO, registry
keywords, awesome-lists, docs site recommendation).

## Phase 2: Understand the product

Read the README, landing page copy, docs, and main features in code. Write:

- **Positioning:** one paragraph: what it is, who it is for, the problem, why
  it is different.
- **Seed keywords:** 10–30 terms users would type: problem phrasing ("how to
  X"), category ("X tool", "X app"), comparison ("Y alternative", "Y vs Z"), and
  long-tail. Tag each with intent: informational, commercial, transactional,
  navigational.
- Use real demand signals where available: Google autocomplete / "People also
  ask" / related searches, Reddit and forum questions, competitor page titles.
  If the user has a Google Search Console MCP or export, pull actual queries,
  striking-distance terms (positions 8–20), and cannibalization.

## Phase 3: Audit the live domain

Use whatever is available: a Search Console MCP, an SEO audit CLI or skill
(e.g. SEOmator / `seo-audit`), Lighthouse or browser DevTools MCP, otherwise
`curl` plus HTML inspection. Checklist: `references/audit-checklist.md`.

Cover, with evidence per finding:
- **Indexing & technical:** status codes, HTTPS, redirect chains, www/non-www,
  `robots.txt`, sitemap validity and coverage, canonicals, `noindex`, hreflang,
  JS-only rendering (compare raw HTML vs rendered), 404 handling, page speed /
  Core Web Vitals hints, mobile.
- **On-page:** titles, meta descriptions, one H1, heading order, internal links,
  orphan pages, image alt, thin/duplicate pages, URL structure.
- **Structured data:** Organization / WebSite / SoftwareApplication / Product /
  Article / FAQ / Breadcrumb as appropriate; validate syntax.
- **Off-page snapshot:** search `"brand"` and `"domain.tld" -site:domain.tld`;
  check GitHub, Reddit, HN (hn.algolia.com), Product Hunt, YouTube, X, directories.
  List what exists; label any backlink count as `estimate`.
- **AI search readiness:** clear factual "what is X" answer on the homepage,
  consistent entity name/description across profiles, crawlable content,
  optional `llms.txt`, and checking whether AI assistants already mention the
  product for its core query.

For each issue: severity (critical/high/medium/low), effort (S/M/L), the fix,
and the repo file that likely implements it.

## Phase 4: Competitor research

Find competitors via searches for the main keywords, "`<product type>`
alternatives", "best `<category>` `<year>`", "`<known competitor>` vs",
AlternativeTo/SaaSHub-style listings, and GitHub topics.

Pick **at least 3 big** (established, ranking for head terms) and **at least 3
small/indie** (solo or small teams that got traction recently). Small ones
matter most: their tactics are the realistic ones.

For each competitor, record (template in `references/report-template.md`):
- Positioning and pricing
- **Launch & distribution:** Product Hunt / HN "Show HN" / Reddit posts (find
  them and note dates and engagement), Indie Hackers, directories, newsletters,
  YouTube/podcasts, marketplace/integration listings, open-source repo, free
  tools, affiliate or partner programs
- **Content:** blog topics, comparison and "alternative" pages, programmatic
  pages, docs/tutorials that rank, templates, glossaries
- **Where their visible links and mentions come from:** listings, awesome-lists,
  roundup articles, guest posts, podcasts, community threads
- What worked (evidence), what is copyable, and **how to do it better**

Close with a gap list: keywords, content types, and venues competitors use or
miss, mapped to opportunities for this project.

## Phase 5: Build the plan

Use `references/venues.md` (submission/posting seed list) and
`references/paid-help.md` (gig guidance). Verify each venue live before
including it; prefer venues where competitors actually got traction.

The plan must contain:
1. **Quick wins (week 1):** technical fixes, Search Console + Bing Webmaster
   Tools setup and sitemap submission, homepage title/description, schema,
   profile consistency.
2. **Content plan:** 10–20 concrete articles/pages, each with target keyword,
   intent, angle (why it beats the current top results), outline (H2s), internal
   links, and CTA. Include comparison/"alternative" pages and at least one
   linkable asset (free tool, data study, template, calculator, open dataset).
3. **Submission & posting plan:** a table of real venues: name, URL, category,
   cost, effort, link type (dofollow/nofollow/unknown; do not guess), expected
   value, best timing, and **ready-to-paste copy** (tagline, short and long
   description, Show HN / Reddit post draft that follows that community's rules).
4. **Outreach plan:** roundup/listicle authors to pitch (found via "best X
   tools" searches), podcasts, newsletters, journalist-request platforms, with a
   short personalised pitch template per type.
5. **Owner's labour plan:** a 30/60/90-day checklist sized to the hours the
   user gave, week by week, with the highest-leverage tasks first.
6. **Paid help:** which gigs are worth buying, search terms to use on Fiverr /
   Upwork / other marketplaces the user names, realistic price ranges labelled
   `estimate` and checked against current listings, how to brief and vet, and
   red flags. Explicitly list gig types to avoid and why.
7. **Measurement:** KPIs, tools, and what "good" looks like at 30 and 90 days;
   UTM convention for posts and submissions.

Prioritise by impact ÷ effort and the user's constraints. Say what to skip.

## Phase 6: Write `MARKETINGSTRATEGY-OPUS.md`

Follow `references/report-template.md`. Write in plain, direct language.

- If the file exists, read it first. Update it in place and append a dated
  `## Changelog` entry rather than overwriting blindly.
- Never include secrets, internal hostnames, or local filesystem paths.
- End the chat with a short summary: domain and source, top 5 actions, number
  of verified venues, and anything that needs the user's input.

## Common mistakes

| Mistake | Instead |
| --- | --- |
| Generic "post on social media" advice | Name the venue, the post, the timing, and why |
| Listing 100 directories | 15–30 verified, relevant ones beat a spam list |
| Recommending bought backlinks | Pay for writing, outreach, design; earn links |
| Inventing traffic/DA numbers | Label estimates and state the method |
| Copying competitors 1:1 | Copy the channel, improve the asset |
| Ignoring the owner's time budget | Size the weekly plan to stated hours |
| Same post on every subreddit | Read each community's rules; tailor or skip |
