---
name: marketplace-search
description: Query the goose-marketplace catalog on GitHub and list skills or MCP entries relevant to the user's request.
---

# Marketplace search

Use when the user wants to find marketplace skills or MCP servers, or asks what is available in the goose marketplace.

## Catalog

Fetch the catalog JSON (hardcoded URL for this demo):

`https://raw.githubusercontent.com/bparees/goose-marketplace/main/catalog/index.json`

Use `curl` or equivalent to retrieve it. The host/org/repo segment must stay in sync with this repository; if the repo is forked, update this skill’s URL to match.

## Behavior

1. Parse `entries` from the JSON.
2. Match the user’s query against `title`, `description`, and `tags` (simple keyword overlap is enough).
3. Return at most **5** entries. For each, show: `id`, `kind`, `title`, and one sentence from `description`.
4. Do **not** invent catalog entries. If nothing matches, say so and suggest broadening the query.
5. Prefer `kind: skill` when the user asks for skills, and `kind: mcp` when they ask for MCP or tools—otherwise include both kinds.

## Branch

The marketplace is versioned on the **`main`** branch only for this demo.
