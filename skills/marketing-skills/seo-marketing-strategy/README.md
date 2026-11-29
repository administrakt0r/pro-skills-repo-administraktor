# seo-marketing-strategy

Run it in any project's repository to get a full SEO audit and a growth plan,
written to `MARKETINGSTRATEGY-OPUS.md` at the repo root.

## What it does

1. Finds the production domain from repo config (package.json, site configs,
   CNAME, deploy files, git remote). Asks you if it can't tell.
2. Audits the live site: technical, on-page, structured data, off-page
   mentions, AI-search readiness.
3. Researches 3+ big and 3+ small competitors: how they launched, what content
   ranks, where their links and mentions come from.
4. Writes a plan: quick wins, a content calendar, verified places to submit and
   post (with ready-to-paste copy), outreach templates, a 30/60/90-day plan for
   your own hours, safe paid gigs to hire for, and KPIs.

It does not edit your site code. For that, use `seo-optimization` or
`seo-web-performance`.

## Prerequisites

- An agent with web search and page-fetch access (required for the audit and
  competitor research).
- Optional: a Google Search Console MCP/export, an SEO audit CLI, Lighthouse or
  a browser DevTools MCP, and the `gh` CLI.

## Install

```bash
npx skills add administrakt0r/pro-skills-repo-administraktor --skill seo-marketing-strategy --global
```

Or copy this directory into your agent's skills folder (see the root README).

## Use

```text
Use the seo-marketing-strategy skill on this project.
```

## Files

- `SKILL.md`: the workflow
- `references/audit-checklist.md`: SEO audit checks
- `references/venues.md`: seed list of launch, directory, and community venues (verify live)
- `references/paid-help.md`: which freelance gigs help, which to avoid
- `references/report-template.md`: structure of `MARKETINGSTRATEGY-OPUS.md`

## Safety

White-hat only. The skill won't recommend buying links, PBNs, spam, or fake
reviews. It reads only tracked repository files and never prints secrets.
