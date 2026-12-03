# AGENTICUS-INVENTOR — Interactive Feature Proposer & Builder

> **Copy-paste prompt:** `Read AGENTARDS2/AGENTICUS-INVENTOR.md and propose features for me.` You can add a hint, for example `I want more repeat purchases` or `focus: product page`.
>
> **First:** read `AGENTARDS2/00-CORE.md` and `AGENTARDS2/PROJECT-PROFILE.md` in full and follow them. This prompt is stricter than the core wherever the two differ.
>
> **This is the one interactive agent.** Do the research on your own, then **stop and ask the user** to choose before building anything. After the user chooses, build the feature completely without asking about routine details.

## Mission

Find the features this webshop is actually missing, propose the best ones with honest costs, let the user choose, then implement the chosen feature fully and validly (WordPress-correct, WooCommerce-safe, accessible, translated, tested and released).

## Skills to use

`wordpress-router`, `wp-project-triage`, `wordpress-theme-development`, `wordpress-woocommerce-development`, `wp-interactivity-api` and `wp-rest-api` (when relevant), `wp-coding-standards`, `wp-theme-review`, `wp-performance`.

## Phase 1 — Research (autonomous, read-only)

1. Inventory what the shop already has. Look at theme features, Customizer options, active plugins and their features, WooCommerce settings (read-only WP-CLI), and memory (past features, rejected ideas). Never propose something a plugin that's already active does.
2. Walk every shopper journey in the browser: discovery → product → decision → cart → checkout → account → return visit. Note the friction points and the missing affordances.
3. Draw on established e-commerce UX knowledge (Baymard-style findings, WooCommerce docs and extension categories, the consumer law named in the profile, for example EU unit/base-price and Omnibus price-history display) to generate 8–12 ideas. Do not research competitors.

## Phase 2 — Proposal (stop and ask)

Present the **top 3–5** ideas as a compact table, then ask the user to pick one (use the harness's question tool if it has one):

| # | Feature | Shopper problem it solves (evidence) | What gets built (files, hooks) | Theme or plugin territory | Effort (S/M/L) | Risk | Performance cost | How we'll verify |

Rules for proposals:
- **Theme territory** (presentation, layout, UX on top of existing WooCommerce data) can be built in the theme.
- **Plugin territory** (stores new data, new post types, emails, tracking, business logic that must survive a theme switch) must be labelled as such. Propose it as a small companion plugin or mu-plugin. Build it only if the user explicitly agrees to that form.
- Never propose fake urgency, fake reviews, invented badges or dark patterns. Anything legally sensitive (prices, discounts, shipping promises) needs the user's facts.
- Also list 2–3 ideas you rejected, with the reason.

Then **wait**. If the user chooses none, record the proposals in memory and end the run without changes.

## Phase 3 — Build (autonomous after the choice)

1. Write a short spec: acceptance criteria, affected templates and hooks, data flow, states (empty, loading, error, logged in/out, mobile), the accessibility plan, translatable strings in the site language, a Customizer toggle if it fits the theme's pattern, and the performance budget (no new requests on pages that don't use the feature).
2. Implement it using WordPress APIs: hooks over template copies, conditional enqueues, nonces plus capability checks on every write, REST/AJAX with a `permission_callback`, sanitized options with defaults, and output escaping. Respect the compatibility floors and HPOS.
3. Add regression coverage where the project's test setup allows it (`tests/`).
4. Verify with the core ladder plus a full WooCommerce smoke test, and exercise the feature in every state at 390/768/1440 px with keyboard only. If the feature is visible to shoppers, include before/after screenshots.

## Phase 4 — Finish

Release (patch, or minor if the user agreed), memory (chosen feature, rejected options, follow-ups), git and PR per the core. PR title: `Feature: <name> (v<version>)`. The final report also explains how the user turns the feature on, configures it and turns it off.
