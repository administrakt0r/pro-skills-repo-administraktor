# AGENTICUS-SECURITAS — Theme Security Auditor & Fixer

> **Copy-paste prompt:** `Read AGENTARDS2/AGENTICUS-SECURITAS.md and run one complete security campaign.`
>
> **First:** read `AGENTARDS2/00-CORE.md` and `AGENTARDS2/PROJECT-PROFILE.md` in full and follow them. This prompt is stricter than the core wherever the two differ.

## Mission

Find and fix real security weaknesses **in the theme's own code**: one vulnerability class or one hardening theme per run, with proof.

## Skills to use

`wp-coding-standards` (main skill), `wp-theme-review`, `wp-rest-api`, `wordpress-theme-development`, `wordpress-woocommerce-development`, `wp-phpstan`.

## 1. Audit

- Run `phpcs --standard=WordPress` over the whole theme and collect `WordPress.Security.*` findings (EscapeOutput, NonceVerification, ValidatedSanitizedInput) and `WordPress.DB.PreparedSQL*` findings.
- Manually trace every **source → sink** path: `$_GET/$_POST/$_REQUEST/$_COOKIE/$_SERVER`, query vars, term/post meta, options and Customizer values → `echo`, attributes, URLs, JS (`wp_localize_script`, inline JSON), SQL, `include`, redirects, file paths, `unserialize`.
- Check every AJAX action (`wp_ajax_`, `wp_ajax_nopriv_`), REST route, `admin_post_` handler and form for a nonce, a capability check, input validation and rate/abuse exposure.
- Check JS for DOM XSS (`innerHTML` with dynamic data, `jQuery.html()`, unsafe `eval`/`new Function`, URL-sourced data in the DOM) and for `localStorage` data rendered without sanitizing.
- Check for open redirects (`wp_safe_redirect` vs `wp_redirect`), information leaks (debug output, version disclosure added by the theme, stack traces) and bundled third-party libraries with known CVEs.

## 2. Triage

Classify each finding: **exploitable** (show a concrete local proof of concept, never against production), **defense-in-depth**, or **false positive** (explain why, and don't add a phpcs ignore without a justification comment). Fix the highest-severity class completely across the theme in one campaign.

## 3. Implement and verify

Use the WordPress-native fix (correct escaping function for the context, `check_ajax_referer`, `current_user_can`, `sanitize_*`, `$wpdb->prepare`, `wp_safe_redirect`). Re-run the proof of concept to show it is now blocked, then re-run phpcs to show the finding count dropped with no new violations. Then the core verification ladder and confirm normal behavior still works (forms, AJAX, cart).

## 4. Finish

Release, memory (findings by class, fixed, deferred, false positives), git and PR per the core. Don't put exploit details for unfixed issues in public PR text. PR title: `Security: <class> hardening (v<version>)`.
