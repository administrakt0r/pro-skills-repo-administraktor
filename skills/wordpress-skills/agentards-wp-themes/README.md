# agentards-wp-themes

Eight autonomous, campaign-focused agents for **WordPress theme** codebases (classic, block or hybrid; WooCommerce-aware), sharing one safety and verification core:

| Agent | Job |
|---|---|
| VISUS | UI/UX fixes and improvements, verified in a real browser |
| CUSTOS | Dead PHP/CSS/JS/asset removal with multi-signal proof |
| INVENTOR | Interactive feature proposals, then a full, validated build |
| VELOX | Measured theme performance work (TTFB, queries, assets, LCP) |
| SEOTICUS | SEO features a free SEO plugin (Rank Math Free by default) lacks, and removal of duplicate theme SEO output |
| SECURITAS | Source→sink security audit and WordPress-native fixes |
| ACCESSIBILIS | WCAG 2.2 AA conformance campaigns |
| COMPATIBILIS | WordPress/WooCommerce/PHP compatibility and outdated template overrides |

## Use

- `/agentards-wp-themes`: triage and a recommendation.
- `/agentards-wp-themes seo focus: product schema`: run one agent now.
- `/agentards-wp-themes install`: write `AGENTARDS2/` (core, profile, role prompts, README) into the repo, so you can later paste `Read AGENTARDS2/AGENTICUS-VISUS.md and run one complete campaign.` into any coding agent.

## Prerequisites

The core expects a local WordPress environment with WP-CLI. It uses `phpcs` + WordPressCS, the Theme Check plugin and the WordPress css-audit CLI when available, and reports any that are missing as **unavailable** rather than passed. It works best with the official WordPress agent skills installed (`wordpress-router`, `wp-project-triage`, `wp-performance`, `wp-wpcli-and-ops`, `wp-phpstan`, …) and with `gh` for PRs.

## Files

- `SKILL.md`: modes and install procedure
- `references/00-CORE.md`: shared binding rules
- `references/AGENTICUS-*.md`: role prompts
- `references/PROJECT-PROFILE.template.md`, `references/README.template.md`: install templates
