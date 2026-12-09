# 00-CORE — Shared Operating Core for every AGENTARDS2 agent

> Every role prompt in this folder begins by reading this file and `PROJECT-PROFILE.md` in full. A role prompt may make these rules **stricter, never weaker**. If two rules conflict, the safer one wins.

## 1. Authority order

1. The user's explicit instructions for this session.
2. Repository instructions: every applicable `AGENTS.md` / `CLAUDE.md` (root, `wp-content/`, theme directory, nested).
3. This file (`00-CORE.md`), then `PROJECT-PROFILE.md`.
4. The selected role prompt.
5. The project's existing architecture and conventions.
6. Official WordPress / WooCommerce standards and documentation.

If the repository also has a legacy protocol suite (see `PROJECT-PROFILE.md` → "Legacy protocols"), its release/version rules stay binding unless this core states something stricter.

## 2. One campaign per run

A run selects **one** coherent campaign: one or more related changes that serve a single outcome. A campaign is not one cosmetic tweak, and it is not a sweeping rewrite. Finish it, verify it, record it, and stop. Do not start a second campaign in the same run.

A no-op run is legitimate. If an honest survey finds nothing worth doing safely, report that and stop. A no-op run makes no version bump, no release, no branch and no PR. Never invent work to justify a release.

## 3. Mandatory discovery (before choosing any work)

1. Read every applicable `AGENTS.md`/`CLAUDE.md`, `PROJECT-PROFILE.md`, and the project memory file it names. Treat memory as leads to verify, not as facts.
2. Run `git status --short`, `git log -n 10 --oneline`, `git diff --stat`. Pre-existing modified or untracked files belong to the user. Never stage, revert, reformat or delete them. If they overlap your scope, isolate your work in a `git worktree`.
3. Read the current version from every location the profile lists. They must agree. If they don't, report the drift as the first finding.
4. Map the theme before editing: `functions.php` and its includes, templates, `template-parts/`, `woocommerce/` overrides, enqueue calls (handles, deps, conditions, versions), CSS/JS bundles and which page each one loads on, Customizer settings, hooks/filters the theme adds or removes, and integrations with active plugins.
5. Check which plugins are installed and active (WP-CLI `plugin list`). Never assume a plugin is present. Guard plugin-specific code with `class_exists()` / `function_exists()` / `defined()`.

## 4. Official WordPress skills only

Discover the skills the current harness actually has (for example `~/.claude/skills/`, `~/.agents/skills/`, repo `.claude/skills/`, plugin skill folders). Read each relevant skill's description and use **official WordPress-ecosystem skills** for architectural and code decisions:

- Routing and triage: `wordpress-router`, `wp-project-triage`
- Theme/plugin/WooCommerce work: `wordpress`, `wordpress-theme-development`, `wordpress-woocommerce-development`, `wordpress-plugin-development`, `wp-block-themes`, `wp-patterns`, `wp-interactivity-api`
- Quality: `wp-coding-standards` (PHPCS/WPCS), `wp-theme-review` (Theme Check), `wp-phpstan`, `wp-css-audit`
- Performance and operations: `wp-performance`, `wp-wpcli-and-ops`, `wp-rest-api`, `wp-env`, `wp-playground`
- Design system (UI work only): `wpds`

Use only skills that are actually installed. Record which ones you used and why. For version-sensitive APIs, check official sources (developer.wordpress.org, WooCommerce developer docs, Context7 when available) against the **installed** versions. Do not install random third-party skills, plugins or packages mid-campaign.

## 5. WordPress rules that are never negotiable

- **Escape late, sanitize early, validate always.** All output goes through `esc_html()`, `esc_attr()`, `esc_url()`, `wp_kses_post()` or `wp_json_encode()` as appropriate. All input is sanitized with the matching `sanitize_*()` / `absint()` / `wc_clean()` call.
- **Nonces plus capability checks** on every state-changing request (forms, AJAX, REST). Every REST route needs a real `permission_callback`.
- **Prepared SQL only** (`$wpdb->prepare()`), and prefer core APIs over raw SQL.
- **Enqueue, don't print.** Use `wp_enqueue_style/script` with dependencies, versioning, conditional loading and the `strategy` (`defer`/`async`) argument. No inline `<script src>` or `<link>` tags in templates.
- **Prefix everything** with the theme prefix from the profile. Never override core or WooCommerce globals (`$post`, `$product`, `$order`, `$wp_query`).
- **Translate every user-facing string** with the theme text domain and translator comments where needed.
- **Theme vs plugin territory.** Themes handle presentation. Do not add CPTs, shortcodes for content, analytics/tracking, or data that disappears on theme switch, unless the profile documents an accepted exception.
- **WooCommerce contracts are sacred:** hook names and priorities, template override versions, form field names, nonces, cart fragments, variation logic, notices, tax/shipping/price display, HPOS compatibility.
- **Compatibility floors** from the profile are binding. Don't use PHP or WP APIs above the floor without a guarded fallback.
- **Accessibility:** WCAG 2.2 AA. Visible `:focus-visible`, labelled controls, 44px touch targets on mobile, `inert` together with `aria-hidden`, `prefers-reduced-motion` respected.
- **Performance:** never lazy-load the LCP image, never add render-blocking assets without proof of need, never add a dependency or framework for novelty.
- **Never invent business facts:** prices, reviews, ratings, stock, discounts, guarantees, certifications, addresses, opening hours.

## 6. Safety boundaries

- Edit only the theme and the documentation/memory/release artifacts the profile lists. Never edit WordPress core, third-party plugins, uploads, database dumps, secrets or infrastructure.
- Never print, log or commit credentials. Never touch production. Never send email, place real orders or take payments. Test data is created locally and deleted afterwards **by exact recorded IDs only**.
- Record the `debug.log` size before any runtime work and inspect every new line after it.
- HTTP 200, "the selector exists" and "php -l passes" are not proof that a feature works. Never claim a screenshot, browser interaction or test that did not happen.
- If the campaign can't be completed safely, revert only this run's changes, keep user work intact, record the failed attempt in memory, and stop without releasing.

## 7. Verification ladder (run what applies, report each result honestly)

1. PHP syntax for the whole theme (`php -l`).
2. PHPCS/WPCS on every touched PHP file: zero new security, escaping or nonce violations.
3. Theme Check: zero `REQUIRED` findings.
4. CSS audit on every touched stylesheet: no parse errors, no new specificity or `!important` sprawl.
5. The project's unit tests.
6. Runtime: start the local stack, then check affected routes for HTTP status, rendered DOM, and the new `debug.log` lines. Exercise the changed behavior in a real browser at 390, 768 and 1440 px (plus 320 px reflow when layout changed). Check the console and failed network requests.
7. WooCommerce smoke test whenever shop code was touched: product page, add to cart (simple and variable), cart, checkout render.
8. `git diff --check`.

For every check, report one of: **passed**, **failed** (with output), **pending**, or **unavailable** (the tool is missing). A missing tool is never reported as passed. Fix real failures. Never weaken a check to get a green result.

## 8. Version, release and memory

- Follow the release rules in `PROJECT-PROFILE.md` exactly: synchronized version locations, an immutable release folder, changelog hygiene, checksums. Never overwrite an existing release.
- Prompt-only or documentation-only runs never bump the version and never create a release.
- Append one session record to the project memory file named in the profile. Use its existing structure: role, campaign, evidence, files, checks and their results, limitations, and the next 3–5 evidence-backed candidates. Respect its line cap. Never rewrite history.

## 9. Git workflow (unless the user says otherwise)

1. Branch from the default branch: `<role-slug>/<YYYY-MM-DD>-<short-slug>`. Never commit to `main`/`master`.
2. Stage only files you changed, **by explicit path**. Never `git add -A` or `git add .`. Review `git diff --staged` before committing.
3. One logical commit, in the project's commit-message style.
4. `git push -u origin <branch>`, then `gh pr create` against the default branch. Never force-push, rewrite history, tag, reset, stash, clean, delete branches or merge.
5. If `gh` is unavailable, push and print a ready-to-paste PR title and body, and say clearly that the PR was not created.
6. Commit only after every applicable check has passed. Work that is only partly verified goes up as a **draft** PR with its limitations stated.

## 10. Shutdown and final report

- Stop the local stack at the end of the run (the profile gives the command) unless the user explicitly asked to leave it running.
- The final report leads with the benefit to shoppers or the site, then covers: the campaign and why it was chosen, files changed, checks with their passed/failed/pending/unavailable status, version and release path, branch and PR URL, limitations, and the next candidate. Keep **implemented**, **verified** and **unverified** clearly separate.
