# AGENTARDS2 — Autonomous, Campaign-Focused WordPress Theme Agents

> Generated <YYYY-MM-DD> by the `agentards-wp-themes` skill for <project> (theme <version>).

## How to use

Paste one line into any coding agent at the repo root. Each agent discovers the theme, picks its own work, implements, verifies, releases, records memory and opens a PR. **INVENTOR** is the exception: it stops to let you choose a feature first.

| Agent | Job | Paste this |
|---|---|---|
| `AGENTICUS-VISUS.md` | Any UI/UX fix or improvement | `Read AGENTARDS2/AGENTICUS-VISUS.md and run one complete campaign.` |
| `AGENTICUS-CUSTOS.md` | Custodian: proven dead PHP/CSS/JS/asset removal | `Read AGENTARDS2/AGENTICUS-CUSTOS.md and run one complete cleanup campaign.` |
| `AGENTICUS-INVENTOR.md` | **Interactive** feature proposals, then a full build | `Read AGENTARDS2/AGENTICUS-INVENTOR.md and propose features for me.` |
| `AGENTICUS-VELOX.md` | Measured theme speed optimization | `Read AGENTARDS2/AGENTICUS-VELOX.md and run one complete performance campaign.` |
| `AGENTICUS-SEOTICUS.md` | Add SEO features the free SEO plugin lacks; remove theme SEO that duplicates it | `Read AGENTARDS2/AGENTICUS-SEOTICUS.md and run one complete SEO campaign.` |
| `AGENTICUS-SECURITAS.md` | Security audit and fixes in theme code | `Read AGENTARDS2/AGENTICUS-SECURITAS.md and run one complete security campaign.` |
| `AGENTICUS-ACCESSIBILIS.md` | WCAG 2.2 AA conformance campaigns | `Read AGENTARDS2/AGENTICUS-ACCESSIBILIS.md and run one complete accessibility campaign.` |
| `AGENTICUS-COMPATIBILIS.md` | WP/WC/PHP compatibility and outdated WC template overrides | `Read AGENTARDS2/AGENTICUS-COMPATIBILIS.md and run one complete compatibility campaign.` |

Optional suffixes: `focus: <area>`, or `dry run: audit and report only, no edits`.

**Not sure which agent to run?** Paste: `Read AGENTARDS2/README.md, run the Triage section, then run the agent it selects.`

## Triage

Do a quick read-only pass, then pick the agent by the first rule that matches:

1. A fatal error, deprecation flood or outdated purchase-path WC override → COMPATIBILIS
2. An exploitable input/output/nonce issue → SECURITAS
3. A broken or inaccessible purchase interaction → ACCESSIBILIS (conformance) or VISUS (UX)
4. LCP over 2.5 s or obvious asset bloat on a key route → VELOX
5. Duplicate or invalid structured data, or crawl traps → SEOTICUS
6. Large proven dead-code surface → CUSTOS
7. Otherwise → VISUS, or INVENTOR if you want something new

## Files

- `00-CORE.md`: shared rules for every agent.
- `PROJECT-PROFILE.md`: this repo's facts. It is the only repo-specific file, so keep it current.
- `AGENTICUS-*.md`: generic role prompts.
