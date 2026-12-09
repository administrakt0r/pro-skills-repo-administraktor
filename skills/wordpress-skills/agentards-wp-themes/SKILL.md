---
name: agentards-wp-themes
description: Use when working in a WordPress theme codebase and the user wants an autonomous campaign agent (UI/UX fixes, dead-code custodian, interactive feature proposals, speed optimization, SEO gaps next to a free SEO plugin, security, WCAG 2.2 AA accessibility, WP/WooCommerce/PHP compatibility), or wants a copy-paste AGENTARDS2 prompt suite installed into the repo. Not for plugin-only repos, headless/non-WordPress sites, or one-off small edits the user has already specified exactly.
license: MIT
metadata:
  version: "1.0.0"
  author: administrakt0r
---

# agentards-wp-themes

A suite of eight self-directed WordPress-theme agents that share one safety and verification core. Each agent works out what to do on its own (except INVENTOR, which asks first), implements one coherent campaign, verifies it to WordPress standards, records memory, and opens a PR.

## Invocation

`/agentards-wp-themes [mode] [focus: …] [dry run]`

| Mode | What happens |
|---|---|
| *(none)* or `help` | Detect the theme, list the agents below, run the read-only **Triage** from `references/README.template.md`, and recommend one. Make no edits. |
| `install` | Write the suite into the repo as `AGENTARDS2/` (see Install). |
| `visus` / `uiux` | UI/UX fix or improvement → `references/AGENTICUS-VISUS.md` |
| `custos` / `cleanup` | Proven dead-code removal → `references/AGENTICUS-CUSTOS.md` |
| `inventor` / `feature` | Interactive feature proposals, then a full build → `references/AGENTICUS-INVENTOR.md` |
| `velox` / `speed` | Measured performance work → `references/AGENTICUS-VELOX.md` |
| `seoticus` / `seo` | SEO gaps vs the free SEO plugin → `references/AGENTICUS-SEOTICUS.md` |
| `securitas` / `security` | Theme security audit and fix → `references/AGENTICUS-SECURITAS.md` |
| `accessibilis` / `a11y` | WCAG 2.2 AA campaign → `references/AGENTICUS-ACCESSIBILIS.md` |
| `compatibilis` / `compat` | WP/WC/PHP compatibility → `references/AGENTICUS-COMPATIBILIS.md` |

## Running an agent directly

1. Read `references/00-CORE.md` in full. It is binding. Role files refer to `AGENTARDS2/00-CORE.md` and `AGENTARDS2/PROJECT-PROFILE.md`, which map to this skill's `references/00-CORE.md` and to the repo's profile.
2. **Profile:** if the repo has `AGENTARDS2/PROJECT-PROFILE.md`, read it and re-verify drift-prone facts. Otherwise build the profile from discovery using `references/PROJECT-PROFILE.template.md`: read every `AGENTS.md`/`CLAUDE.md`, theme headers, enqueues, the local environment (docker-compose, wp-env, Local, DDEV), WP-CLI access, tests, release conventions, and any existing agent prompt suites (their rules stay binding). Hold the profile in context and offer to save it with `install`.
3. Read the selected role file and run exactly one campaign. Apply `focus:` and `dry run` if given (a dry run is audit-and-report only, with no edits, release, branch or PR).
4. Use only official WordPress-ecosystem skills that are actually installed (`00-CORE.md` §4), and record which ones you used.

## Install

1. If `AGENTARDS2/` already exists, diff each file against `references/` and show the differences. Overwrite only with the user's agreement, and never touch `PROJECT-PROFILE.md` or memory files without asking.
2. Copy `references/00-CORE.md` and every `references/AGENTICUS-*.md` into `AGENTARDS2/` unchanged.
3. Generate `AGENTARDS2/PROJECT-PROFILE.md` from the template **with evidence only**. Mark anything unverified as `unknown — verify`. If the repo has no memory file, point the profile at `AGENTARDS2/MEMORY.md` and create it with the sections the template lists.
4. Generate `AGENTARDS2/README.md` from `references/README.template.md`.
5. Optionally add one line to the repo's `AGENTS.md` pointing at `AGENTARDS2/README.md` (ask first).
6. Install changes no theme code and bumps no version. Report the files created. Commit only if the user asks.

## Guarantees every agent keeps (summary of `00-CORE.md`)

- One campaign per run. A no-op run is valid and makes no release.
- Edits stay inside the theme plus its docs, release and memory files. Never core, third-party plugins, uploads, secrets or production.
- WordPress musts: escape late, sanitize early, nonces plus capability checks, prepared SQL, proper enqueues, prefixing, i18n, theme vs plugin territory, WooCommerce contracts, and the compatibility floors.
- Verification ladder: php -l, PHPCS/WPCS, Theme Check, CSS audit, tests, real-browser runtime and a WooCommerce smoke test, `git diff --check`. Each check is reported as passed, failed, pending or unavailable.
- Branch → explicit-path commit → PR. No force-push, no merge, no commit to the default branch.
- Stop the local stack at the end of the run.
