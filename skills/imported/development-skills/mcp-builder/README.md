# mcp-builder

Guide for building high-quality MCP (Model Context Protocol) servers that let
LLM agents use external services through well-designed tools, in TypeScript
(recommended) or Python (FastMCP), plus a harness for evaluating them.

## Overview

The skill walks an agent through four phases: research and planning, implementation,
review and testing, and evaluation. It covers tool naming and schema design,
pagination and context budgets, actionable errors, transport choice (stdio vs.
streamable HTTP), authentication, and a question/answer evaluation suite that
measures whether an agent can complete realistic tasks with the server.

## Prerequisites

- Node.js and npm (TypeScript servers) or Python 3 (FastMCP servers)
- For the evaluation harness: `pip install -r scripts/requirements.txt`
  (`anthropic`, `mcp`) and `ANTHROPIC_API_KEY` set in the environment
- Pass service credentials to the harness from environment variables
  (`-e KEY="$VALUE"`), never as literals, to keep them out of shell history

## Directory Structure

```text
mcp-builder/
├── SKILL.md                       Main four-phase workflow
├── README.md                      This file
├── LICENSE                        Apache-2.0 (upstream)
├── reference/
│   ├── mcp_best_practices.md      Universal MCP design guidelines
│   ├── node_mcp_server_v2.md      TypeScript SDK v2 guide
│   ├── node_mcp_server.md         TypeScript SDK v1 guide (existing projects)
│   ├── python_mcp_server.md       Python / FastMCP guide
│   └── evaluation.md              How to write evaluation questions
└── scripts/
    ├── evaluation.py              Runs an XML eval suite against a server
    ├── connections.py             stdio / SSE / streamable HTTP clients
    ├── example_evaluation.xml     Sample evaluation file
    └── requirements.txt
```

## Example Prompts

```text
Build an MCP server in TypeScript for the Acme REST API with read-only tools
for listing and searching projects, with pagination and clear error messages.
```

```text
Review my Python FastMCP server for tool naming, input validation, and
annotations (readOnlyHint / destructiveHint), then write 10 evaluation questions.
```

```text
Run the evaluation harness against my stdio server and summarize which tools
the agent misused.
```

## Upstream Provenance

- Author: Anthropic
- Upstream: https://github.com/anthropics/skills (`skills/mcp-builder`)
- Commit: `c82f95bc9d46711013adb11f692bcd915f559ce0`
- License: Apache-2.0 (full text in [`LICENSE`](LICENSE)); upstream ships no
  `NOTICE` file for this skill

### Local modifications

- Frontmatter `license` changed to the SPDX identifier `Apache-2.0`
- Retired default model `claude-3-7-sonnet-20250219` (and the
  `claude-3-5-sonnet-20241022` example) replaced with `claude-sonnet-5-5` in
  `scripts/evaluation.py` and `reference/evaluation.md`
- `scripts/evaluation.py`: the agent loop now answers every `tool_use` block in
  a turn (upstream handled only the first, which the API rejects when the model
  issues parallel tool calls)
- `reference/evaluation.md`: credential examples read from environment variables
  instead of inline literals
- `scripts/evaluation.py` / `scripts/connections.py` (fixes from Codex review):
  tool results are serialized from MCP content models to text; repeated
  `-e`/`-H` flags accumulate; all final text blocks are joined before answer
  extraction; `tools/list` follows `nextCursor`; docs and examples put the
  evaluation file before the variadic `-a`/`-e`/`-H` options
- `reference/node_mcp_server.md`: the v1 streamable HTTP examples build a fresh
  server per request through a `createServer()` factory
