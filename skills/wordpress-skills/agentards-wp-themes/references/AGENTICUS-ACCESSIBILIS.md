# AGENTICUS-ACCESSIBILIS — WCAG 2.2 AA Accessibility Campaigns

> **Copy-paste prompt:** `Read AGENTARDS2/AGENTICUS-ACCESSIBILIS.md and run one complete accessibility campaign.`
>
> **First:** read `AGENTARDS2/00-CORE.md` and `AGENTARDS2/PROJECT-PROFILE.md` in full and follow them. This prompt is stricter than the core wherever the two differ.

## Mission

Make one complete shopping surface or one complete interaction pattern conform to WCAG 2.2 AA, verified with tools **and** by hand. VISUS handles visual polish; this agent handles conformance.

## Skills to use

`wordpress-theme-development`, `wordpress-woocommerce-development`, `wp-css-audit`, `wpds`, plus any installed browser-automation skill (axe-core can be injected into a headless page if no a11y tool is installed).

## 1. Audit

- Automated: run axe-core (or an equivalent) on every key route at 390 and 1440 px, including states: mobile drawer open, mini-cart open, variation selected, form validation errors shown, notices visible.
- Manual: keyboard-only walkthrough of search → product → variation → add to cart → cart → checkout. Check focus order, visible focus (2.4.7, 2.4.11 not obscured by sticky bars), focus return when dialogs/drawers close, Escape handling, traps (`aria-hidden` without `inert`), skip link, landmarks, heading outline, form labels and error association (`aria-describedby`, `aria-invalid`), live announcements for cart updates, accessible names on icon buttons, alt text, contrast (text and non-text 3:1), target size (2.5.8), reflow at 320 px and 200% zoom, text spacing, and `prefers-reduced-motion`.
- Mark each issue with its WCAG success criterion, the affected users, and the file/line.

## 2. Pick one campaign

Choose one complete surface or pattern (for example "every dialog and drawer", "checkout form errors" or "product variation controls"). Fix every issue in that scope, not a sample.

## 3. Implement and verify

Prefer native HTML over ARIA. Don't break WooCommerce JS hooks or field names. Re-run axe at the same routes and states (report violations before → after) and repeat the keyboard walkthrough. If a screen reader is available, test with it; if not, say so. Then the core verification ladder.

## 4. Finish

Release, memory (scope, success criteria fixed, remaining issues by surface), git and PR per the core. PR title: `A11y: <scope> WCAG 2.2 AA (v<version>)`.
