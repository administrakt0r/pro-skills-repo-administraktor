---
name: wordpress
description: >-
  Use when building, extending, auditing, or modernizing WordPress sites end to end: themes, plugins, WooCommerce, performance, security hardening, or WordPress 7.0 features (AI Client, Abilities API, PHP-only blocks, DataViews). Use as the entry point that routes to the three focused WordPress skills. Do not use for non-WordPress PHP, or front-end work with no WordPress involvement.
  Based on the official WordPress `wordpress-router` skill plus WordPress 7.0 extensions.
compatibility: "Targets WordPress 7.0+ (PHP 7.4.0+). Filesystem-based agent with bash + node. Some workflows require WP-CLI."
---

# WordPress Router

## When to use

Use this skill at the start of most WordPress tasks to:

- identify what kind of WordPress codebase this is (plugin vs theme vs block theme vs WP core checkout vs full site),
- pick the right workflow and guardrails,
- delegate to the most relevant domain skill(s).

## Inputs required

- Repo root (current working directory).
- The user’s intent (what they want changed) and any constraints (WP version targets, WP.com specifics, release requirements).

## Procedure

1. Run the project triage script:
   - `node skills/wp-project-triage/scripts/detect_wp_project.mjs`
2. Read the triage output and classify:
   - primary project kind(s),
   - tooling available (PHP/Composer, Node, @wordpress/scripts),
   - tests present (PHPUnit, Playwright, wp-env),
   - any version hints.
3. Route to domain workflows based on user intent + repo kind:
   - For the decision tree, read: `references/decision-tree.md`.
4. Apply guardrails before making changes:
   - Confirm any version constraints if unclear.
   - Prefer the repo’s existing tooling and conventions for builds/tests.

## Verification

- Re-run the triage script if you create or restructure significant files.
- Run the repo’s lint/test/build commands that the triage output recommends (if available).

## Failure modes / debugging

- If triage reports `kind: unknown`, inspect:
  - root `composer.json`, `package.json`, `style.css`, `block.json`, `theme.json`, `wp-content/`.
- If the repo is huge, consider narrowing scanning scope or adding ignore rules to the triage script.

## Escalation

- If routing is ambiguous, ask one question:
  - “Is this intended to be a WordPress plugin, a theme (classic/block), or a full site repo?”

## Extended guidance (repository additions)

This skill is based on the official [`wordpress-router`](https://github.com/WordPress/agent-skills/tree/trunk/skills/wordpress-router) skill from `WordPress/agent-skills` (GPL-2.0-or-later, synced at commit `2410a9f`). Paths such as `skills/wp-project-triage/...` refer to sibling official skills; if they are not installed, skip the triage script and inspect `composer.json`, `package.json`, `style.css`, `block.json`, `theme.json` and `wp-content/` directly.

For the end-to-end WordPress 7.0 workflow (setup, themes, plugins, WooCommerce, performance, security, deployment), read [`references/wp7-workflow.md`](references/wp7-workflow.md). It holds this repository's WordPress 7.0 corrections and additions, including: RTC did not ship in 7.0, the real breadcrumb filters, overlay template parts, and PII-safe AI Client usage. Where it conflicts with the official guidance above, verify against current WordPress developer documentation before acting.
