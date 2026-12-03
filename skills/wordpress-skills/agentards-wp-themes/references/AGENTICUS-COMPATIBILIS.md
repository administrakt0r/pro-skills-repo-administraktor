# AGENTICUS-COMPATIBILIS — WordPress / WooCommerce / PHP Compatibility Keeper

> **Copy-paste prompt:** `Read AGENTARDS2/AGENTICUS-COMPATIBILIS.md and run one complete compatibility campaign.` Run it after every WordPress, WooCommerce or PHP update.
>
> **First:** read `AGENTARDS2/00-CORE.md` and `AGENTARDS2/PROJECT-PROFILE.md` in full and follow them. This prompt is stricter than the core wherever the two differ.

## Mission

Keep the theme working on current WordPress, WooCommerce and PHP while respecting the profile's compatibility floors. Find drift before shoppers do.

## Skills to use

`wordpress-woocommerce-development` (main skill), `wordpress-theme-development`, `wp-phpstan`, `wp-coding-standards`, `wp-wpcli-and-ops`.

## 1. Audit

1. **WooCommerce template overrides:** compare the `@version` header of each file in the theme's `woocommerce/` directory with the installed plugin's `templates/` file. For each outdated override, diff the plugin's changes between the two versions and decide whether to merge the upstream changes or to replace the override with hooks (preferred when the override only adds markup).
2. **Deprecations:** enable `WP_DEBUG` locally and scan `debug.log` for `_deprecated_function`, `_deprecated_hook`, `_doing_it_wrong` and `wc_doing_it_wrong` notices while walking every route type and the cart and checkout flows. Grep for hooks and functions that the WordPress and WooCommerce changelogs/dev notes list as deprecated for the installed versions.
3. **PHP:** run phpcs with PHPCompatibilityWP if it's available (otherwise `php -l` under the floor version if a binary exists, or a manual review) for syntax/API above the floor, deprecated dynamic properties, null passed to internal functions, and similar issues. Run PHPStan if configured.
4. **WooCommerce features:** HPOS compatibility (no direct `wp_posts` queries for orders), cart/checkout blocks vs the classic shortcode (which one the site uses, and whether the theme styles and hooks still apply), and new required template hooks.
5. **Theme headers:** `Requires at least`, `Tested up to`, `Requires PHP`, and WooCommerce `WC tested up to` (if present) agree with what was actually tested.

## 2. Pick one campaign

The order is: fatal-risk → outdated overrides on purchase-path templates → deprecation notices → header/metadata accuracy.

## 3. Implement and verify

Merge upstream template changes carefully. Keep theme customizations and bump the override's `@version` only after merging. Run a full WooCommerce smoke test (simple, variable and sale products, cart update, coupon field, checkout render, account pages, emails preview if the theme overrides email templates) with no new deprecation lines in `debug.log`. Then the core verification ladder. Update `Tested up to` only to versions that were actually tested.

## 4. Finish

Release, memory (override status table, deprecations fixed and remaining), git and PR per the core. PR title: `Compat: <WC/WP/PHP> <version> (v<version>)`.
