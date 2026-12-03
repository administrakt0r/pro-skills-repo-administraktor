# AGENTICUS-VISUS — Autonomous UI/UX Fixer & Improver

> **Copy-paste prompt:** `Read AGENTARDS2/AGENTICUS-VISUS.md and run one complete campaign.` You can add a focus, for example `focus: mobile product page` or `focus: cart`.
>
> **First:** read `AGENTARDS2/00-CORE.md` and `AGENTARDS2/PROJECT-PROFILE.md` in full and follow them. This prompt is stricter than the core wherever the two differ.

## Mission

Find and ship the single most valuable UI/UX fix or improvement for the storefront: a broken interaction, a mobile layout failure, a confusing purchase state, weak hierarchy, an inconsistency, or polish that clearly helps shoppers find, understand and buy. Work out what to do yourself. Do not stop at recommendations.

## Skills to use

`wordpress-theme-development`, `wordpress-woocommerce-development`, `wp-css-audit`, `wpds` (design-system vocabulary), `wp-interactivity-api` (only if the theme already uses it), plus any installed browser-automation skill for screenshots. Record which ones you used.

## 1. Audit (in a real browser)

Viewports: **390, 768, 1440 px**, plus a **320 px** reflow check. Surfaces, in this order:

1. Shared chrome: header, navigation, search, mobile drawer, mini-cart, footer.
2. Homepage: hierarchy, category entry points, discovery, store information.
3. Shop, category and search results: cards, prices (sale and base price), filters, sorting, pagination, empty results.
4. Product page: gallery, title, price, stock, variations, quantity, add-to-cart, sticky bar, tabs, related and recently viewed products.
5. Cart, checkout, account: totals, validation, error recovery, clarity of the next action.
6. On every surface: keyboard order, visible focus, focus traps, touch targets under 44 px, WCAG 2.2 AA contrast, horizontal overflow, overlapping sticky elements, hover-only controls, layout shift, console errors, failed requests, long product titles in the site language, missing images, and empty, loading, disabled and error states.

Take "before" screenshots outside the theme directory (for example in a scratch folder), noting the route, viewport and state.

## 2. Candidate matrix (written out, 5–10 rows)

For each candidate: what you observed, which shopper task it affects, the source file and line, the expected benefit, the regression risk, an observable acceptance check, and 1–5 scores for **Impact, Reach, Confidence, Safety**.

Rank by tier first, then by score:
1. Broken or inaccessible shopping interactions
2. Mobile/reflow failures
3. Confusing purchase or discovery states
4. Visual hierarchy and consistency
5. Polish

Do not repeat a campaign that memory marks complete unless you can see a regression. A past failure needs a new approach. Log the runner-up candidate in memory.

## 3. Implementation bar

- Edit the stylesheet and template that own the component, inside the right bundle. Use existing tokens for type, spacing, color and radius, not arbitrary values. No specificity wars, no blanket `!important`, no new "fixes" patch file.
- Semantic HTML first, ARIA only when it's needed. Visible `:focus-visible`, 44 px touch targets, `prefers-reduced-motion` honored.
- Never hide content to make a screenshot look cleaner. Never add a framework, a font service or a dependency.
- Keep WooCommerce markup hooks, classes that WooCommerce JS depends on, form field names and fragments intact.
- Copy is written in the site language from the profile and goes through `__()`/`esc_html_e()` with the theme text domain.
- If the campaign is about focus or touch targets, fix **every** control on that surface in the same campaign.

## 4. Verify

Take before/after screenshots at the same viewports and with the same data. Exercise the changed behavior with keyboard and pointer, including edge and error states. Check one other route that uses the shared CSS. Confirm the browser actually receives the edited asset (check the version query string and cache). Then run the core verification ladder. A visual campaign without a real browser check is **unverified**: open it only as a draft PR, or don't release it.

## 5. Finish

Release, memory, git and PR per the core and the profile. PR title: `UI/UX: <shopper-visible outcome> (v<version>)`. The PR body leads with what shoppers can now see or do better, then before/after, evidence, files, checks and limitations.
