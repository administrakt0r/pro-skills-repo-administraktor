# PROJECT-PROFILE — <Project name>

> Repository-specific facts every AGENTARDS2 agent reads after `00-CORE.md`. Fill in every field **from evidence** (files, WP-CLI, docker-compose, AGENTS.md). Write `unknown — verify` instead of guessing. Last verified: <YYYY-MM-DD> (theme <x.y.z>, WP <x.y>, PHP <x.y>, WC <x.y or n/a>).

## Identity

- **Site:** <what the site sells/does, audience>
- **Theme:** <classic PHP | block (FSE) | hybrid | child of X> at `<path>`. Slug/ZIP dir `<slug>`, text domain `<domain>`, prefix `<prefix>_`.
- **Language:** <site language(s) for shopper-facing copy>
- **Distribution:** <private client | WordPress.org | marketplace>. <Which review rules apply.>
- **Compatibility floors (binding):** WordPress <x.y>, PHP <x.y>. Local test stack: <versions>.
- **Consumer-law notes:** <e.g. EU base price / Omnibus, or none>

## Architecture map (verify each run)

- <Main files and what they own; size of functions.php; include structure>
- <CSS/JS asset layout, bundles and the conditional that loads each one>
- <Templates, template-parts, woocommerce/ overrides, theme.json/parts if block theme>
- **Active plugin integrations:** <SEO plugin + tier, cache, page builder, WC extensions> and how the theme guards them.
- **Theme-owned SEO output:** <JSON-LD, meta, breadcrumbs the theme prints>

## Commands

- Start / stop local stack: `<command>` / `<command>`. Always stop at the end of a run.
- Site URL: `<url>` · admin `<url>/wp-admin`
- WP-CLI: `<exact command prefix>`
- PHP lint: `find <theme path> -name "*.php" -exec php -l {} +`
- PHPCS: `phpcs --standard=WordPress <file>`
- Theme Check: `<command or unavailable>`
- CSS audit: `<command or unavailable>`
- Tests: `<command or none>`
- Debug log: `<path>`

## Version and release rules

- Version locations that must agree: <style.css Version, PHP constant, readme Stable tag, changelog, …>
- Release artifact: <immutable folder / ZIP / tag convention, or "no release artifacts — version bump + changelog only">
- Bump policy: <patch for fixes; minor needs user confirmation>

## Memory

- **Project memory file:** `<path, e.g. AGENTARDS2/MEMORY.md>` (create with sections: Current state · Session records · Attempted and reverted · Known issues · Next candidates). Cap: <lines>. Session headings tagged `[AGENTARDS2:<ROLE>]`.

## Legacy protocols

<Other agent prompt suites in the repo and which of their rules remain binding, or "none">

## Git

- Default branch `<main>`, remote `<origin>`, PR tool `<gh | none>`. Commit style: `<convention>`.
