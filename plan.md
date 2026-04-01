# Goose Marketplace — Demo Plan

This document outlines a **GitHub-hosted** marketplace for Goose skills and MCP server definitions, plus companion skills to **discover** entries and **apply** them into the user’s Goose configuration.

Constraints: **no dedicated marketplace server or custom protocols**—only repository contents and raw URLs (or GitHub Pages later if desired).

---

## Decisions (demo scope)

| Topic | Choice |
|--------|--------|
| **MCP distribution** | All MCP entries are **container images**. The user runs the images they want. Every MCP template includes run instructions in the form **`podman run -p <host>:<container> <image>`** (adjust ports as documented). |
| **Versioning** | **`main` branch only**—no tags or release branches for the demo. |
| **Catalog scope** | **This repository only**—no links to external skills or MCP content in the catalog. |
| **Catalog URL in skills** | **Hardcoded** raw URL to `catalog/index.json` for now (no env var). |
| **Hosting** | Default is GitHub raw URLs; the same files could be mirrored elsewhere without changing the approach. |
| **Airgapped / rate limits** | **Out of scope** for the demo. |
| **Goose paths (Linux)** | Use **`$HOME`-based paths** only—for now assume config and skills live under something like **`~/.config/goose/`** (exact filenames to align with Goose docs when implementing the apply skill). |
| **Idempotency** | If an extension or skill is already present: **skip and warn**. |
| **Security** | **Not a concern** for the demo. |

---

## 1. Marketplace “server” (static on GitHub)

### Role

Provide a **machine-readable catalog** of skills and MCP templates so clients (and Goose skills) can list, search, and fetch artifacts without a backend.

### Layout (this repo)

| Path | Purpose |
|------|---------|
| `catalog/index.json` | **Authoritative index**: `entries[]` with stable `id`, `kind` (`skill` \| `mcp`), metadata, and **paths** to content in-repo. |
| `skills/<id>/` | Per-skill folder: `SKILL.md` (and assets). |
| `mcp/<id>/` | Per-MCP template: `README.md` (Podman run + port notes), `config.fragment.yaml` (snippet matching `extensions.<name>` in `config.yaml`). |

Optional later: `catalog/index.md`, GitHub Pages UI.

### Fetching

Raw URL pattern:

`https://raw.githubusercontent.com/<org>/<repo>/main/catalog/index.json`

### Index entries

Each entry includes:

- **Identity**: `id`, `kind`.
- **Discovery**: `title`, `description`, `tags[]`.
- **Paths**: e.g. `skill_dir` for skills; `readme` + `config_fragment` for MCP.

**MCP entries** assume the server is reached at an HTTP URL after `podman run -p …`; the fragment’s `uri` (e.g. `http://127.0.0.1:<port>/mcp`) must stay consistent with the README.

### Starter content (in repo)

- **Skill**: `marketplace-search` — fetches the catalog and matches user queries to entries.
- **MCP template**: `demo-http-mcp` — README + `config.fragment.yaml` illustrating container + Goose wiring.

---

## 2. Skill: query the marketplace (discovery)

### Role

When the user describes a task or asks what is available, Goose uses **`marketplace-search`** to load the catalog and suggest relevant `id`s.

### Behavior

1. **Load** `catalog/index.json` from the hardcoded raw URL in `skills/marketplace-search/SKILL.md`.
2. **Match** using keyword/tag overlap on `title`, `description`, `tags` (optional LLM ranking only if it helps the demo).
3. **Present** at most ~5 entries with `id`, `kind`, `title`, short rationale.
4. **Never** invent entries not in the JSON.

---

## 3. Skill: add tool/skill to Goose configuration (apply)

### Role

Given a catalog **`id`** and **`kind`**, merge the artifact into the user’s Goose setup on **Linux** using **`$HOME`-relative paths** (concrete subpaths TBD to match Goose).

### Behavior

1. Resolve `id` via `catalog/index.json`.
2. **Skill**: copy `skills/<id>/` into the user skills directory (or merge files); **if already present → skip and warn**.
3. **MCP**: merge `config.fragment.yaml` under `extensions` in `config.yaml`; **if that extension key exists → skip and warn**. Point the user at the MCP’s `README.md` for **`podman run -p …`**.
4. **Backup** `config.yaml` before edits (e.g. `config.yaml.bak`).
5. Remind the user to start the container and reload Goose.

---

## 4. Implementation order

1. ~~`catalog/index.json` plus one skill + one MCP template~~ (started: `marketplace-search`, `demo-http-mcp`).
2. Implement the **apply** skill (dry-run optional; then real writes).
3. Short README: catalog URL, demo flow (query → pick → apply → `podman run` → restart Goose).

---

## 5. Non-goals (demo)

- Private repos, auth, signing, production SLAs.
- Non-Linux path layouts (can be added later).

---

## 6. Reference: sample Goose config

See `sample_goose_config_dir/config.yaml`: platform extensions and **`streamable_http`** MCP entries (`uri`, `timeout`, etc.). MCP fragments in this marketplace follow that shape; run instructions are always **Podman** with explicit port mapping.
