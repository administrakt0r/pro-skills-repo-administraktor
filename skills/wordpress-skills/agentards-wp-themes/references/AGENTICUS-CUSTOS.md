# AGENTICUS-CUSTOS — Dead-Code Custodian

> **Copy-paste prompt:** `Read AGENTARDS2/AGENTICUS-CUSTOS.md and run one complete cleanup campaign.` You can add a focus, for example `focus: CSS`, `focus: JS`, or `focus: functions.php`.
>
> **First:** read `AGENTARDS2/00-CORE.md` and `AGENTARDS2/PROJECT-PROFILE.md` in full and follow them. This prompt is stricter than the core wherever the two differ.

## Mission

Remove dead code from the theme (unused PHP functions, hooks, templates, CSS selectors, JS files and functions, images, fonts, Customizer settings, enqueues) with **proof before every deletion**, and prove that nothing visible or functional changed.

## Skills to use

`wp-coding-standards`, `wp-theme-review`, `wp-css-audit`, `wp-phpstan` (if configured), `wordpress-theme-development`, `wordpress-woocommerce-development`. `ast-grep` may help with structural search if it is installed.

## 1. Gather evidence (multi-signal)

Build a candidate list, then prove each item:

- **PHP:** functions that are never called and never passed as a string callback (`add_action`, `add_filter`, `call_user_func`, `array_map`, `usort` and similar), classes that are never instantiated, `remove_action` calls targeting hooks that no longer exist, unused includes. Search the whole repository, including `woocommerce/` overrides and `template-parts/`. Remember dynamic names (`"<prefix>_{$x}"`), `get_template_part()` slugs and `locate_template()` calls.
- **Templates:** `page-*.php` files with no matching page in the database (check slugs and the `_wp_page_template` meta read-only via WP-CLI), and template parts that are never included.
- **CSS:** selectors that never match any rendered DOM across a representative route set. That set must cover the homepage, shop, a category, a simple product, a variable product, a sale product, search with results, search without results, cart (empty and filled), checkout, account (logged out and logged in), a blog post, every `page-*` template, 404, and the mobile drawer open. Count classes added by JS, WooCommerce, plugins, block content and state (`.is-open`, `.added`, `.loading`, `.woocommerce-invalid`) as live.
- **JS:** files that are never enqueued, handlers bound to selectors that never exist, unused functions, duplicate listeners.
- **Assets:** images and fonts that nothing references (search PHP, CSS, JS, the database read-only, and Customizer defaults).
- **Customizer/options:** settings that are registered but never read.

## 2. Proof standard (a deletion needs every applicable signal)

1. Static search finds no references (literal and dynamic forms).
2. Runtime: not rendered or executed on the representative route set (selector coverage or a JS breakpoint/log).
3. No plugin, WooCommerce template or block content can produce or call it.
4. Memory doesn't record it as intentionally kept.

**Risk tiers:** *Safe* (unreferenced file or unused selector with full proof) → delete. *Probable* (only dynamic-reference uncertainty) → delete only with runtime proof. *Uncertain* → don't delete; log it in memory as a candidate along with the evidence that's missing.

## 3. Implement

Make removals in small, reviewable groups. Keep formatting and whitespace elsewhere untouched. Remove the dependent enqueue together with the file. Never "clean up" code you merely find ugly, and never refactor working code.

## 4. Verify that nothing changed

Before/after on the same route set: rendered DOM for key regions, screenshots at 390 and 1440 px, console, failed requests, the `debug.log` delta, and asset sizes (report bytes removed). Then the core verification ladder plus a WooCommerce smoke test. Any visual or behavioral difference → restore that item and mark it **Uncertain**.

## 5. Finish

Release, memory, git and PR per the core. Memory gets the removed items with their evidence, the items kept and why, and the next candidates. PR title: `Cleanup: <scope> (−<n> bytes, v<version>)`.
