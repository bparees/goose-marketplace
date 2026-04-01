# Goose Marketplace — Demo Plan

This document outlines how to build a **GitHub-hosted** marketplace for Goose skills and MCP server definitions, plus two companion skills: one to **discover** relevant entries from the marketplace, and one to **apply** chosen items into the user’s Goose configuration.

Constraints: **no dedicated marketplace server or custom protocols**—only what GitHub already provides (repository contents, raw URLs, optional GitHub Pages).

---

## 1. Marketplace “server” (static on GitHub)

### Role

Provide a **machine-readable catalog** of skills and MCP server templates so clients (and Goose skills) can list, search, and fetch artifacts without a backend.

### Suggested layout (single repo, e.g. this repo)

| Path | Purpose |
|------|---------|
| `catalog/index.json` | **Authoritative index**: array of entries or a small taxonomy (categories, tags). Each entry has stable `id`, `kind` (`skill` \| `mcp`), display metadata, and **pointers** to content. |
| `skills/<id>/` | Per-skill folder: at minimum `SKILL.md` (and any assets referenced by the skill). |
| `mcp/<id>/` | Per-MCP template: e.g. `README.md`, **example** `config.fragment.yaml` (YAML snippet matching `config.yaml`’s `extensions.<name>` shape), optional `env.example`. |

Optional for the demo:

- `catalog/index.md` — human-readable list (nice for README links).
- **GitHub Pages** — static `index.html` that loads `index.json` for a simple browse UI (still “just GitHub”).

### How clients fetch data (no new protocols)

- **Raw file URLs**: `https://raw.githubusercontent.com/<org>/<repo>/<ref>/catalog/index.json`
- **GitHub API** (if you want directory listing or metadata): optional; for a demo, a single `index.json` is enough and avoids API auth concerns.

### Index entry shape (illustrative)

Each entry should include fields that support **search** and **apply**:

- **Identity**: `id`, `kind`, `version` (or commit pin).
- **Discovery**: `title`, `description`, `tags[]`, optional `category`.
- **Fetch**: `path` or explicit URLs to `SKILL.md` / MCP fragment (relative to repo root is fine).
- **Apply hints** (especially for MCP): `type` (e.g. `streamable_http`), notes on required env vars, whether URI is user-specific (localhost, API keys).

### Open questions

- **Versioning**: Pin marketplace consumption to a **branch** (`main`) vs **tag** (`v1`) for reproducibility during the demo.
- **Scope**: Should the catalog include **only** redistributable skills, or also **links** to external repos (adds complexity for “apply”).
- **MCP runtime**: Templates can list `uri: http://127.0.0.1:…` as in the sample config; the demo should document that users still run MCP processes locally—the marketplace only ships **configuration templates**, not the servers themselves.

### Best-practice suggestions (demo level)

- Keep `index.json` **small and flat**; avoid deep nesting.
- Use **stable IDs** (slug-like) so skills can reference `id` in user instructions.
- Add a **checksum or commit SHA** in the index only if you want to detect stale installs; otherwise skip for the demo.

---

## 2. Skill: query the marketplace (discovery)

### Role

When the user describes a task (“I need to work with Kubernetes”, “add an MCP for Slack”), Goose uses this skill to **retrieve and narrow** marketplace entries—without requiring the user to browse GitHub manually.

### Behavior

1. **Load** `catalog/index.json` from the configured raw URL (see “Configuration” below).
2. **Match** user intent to entries using:
   - keyword/tag overlap on `title`, `description`, `tags`; and/or
   - optional short LLM pass *inside the skill workflow* to rank top-N entries (still demo-friendly).
3. **Present** a short list (IDs, titles, one-line why) and ask which to install—or proceed if the user named one clearly.

### Skill artifacts

- `SKILL.md` with front matter / triggers aligned with Goose’s skill conventions.
- Clear **instructions** for the model: always cite `id`, never invent entries not in the index.

### Configuration

- Single constant or env var, e.g. `GOOSE_MARKETPLACE_INDEX_URL`, defaulting to this repo’s raw `index.json` URL—keeps the skill portable across forks.

### Open questions

- **Offline / air-gapped**: Not a goal for the demo; could note “requires network to GitHub.”
- **Rate limits**: Raw GitHub is usually fine for light use; if needed, document caching (“fetch once per session”) in the skill text.

### Best-practice suggestions (demo)

- Prefer **deterministic** keyword ranking first; add LLM ranking only if it improves the story.
- Cap results (e.g. top 5) to keep turns short.

---

## 3. Skill: add tool/skill to the user’s Goose configuration (apply)

### Role

Take a chosen marketplace **`id`** and **`kind`** and merge the corresponding artifact into the user’s Goose setup:

- **Skill**: copy or symlink `skills/<id>/` into the user’s Goose skills directory (exact path depends on Goose’s layout on disk—see open questions).
- **MCP**: merge a **YAML fragment** into `config.yaml` under `extensions.<name>`, following the same structure as existing entries (e.g. `streamable_http`, `uri`, `envs`, `timeout`).

### Behavior

1. Resolve `id` → paths using the index (or fetch manifest for that `id`).
2. Fetch `SKILL.md` / MCP template from the repo (raw URL or local clone if the repo is already present).
3. **Backup** existing `config.yaml` (copy to `config.yaml.bak`) before edits.
4. For YAML: **parse**, insert new extension block, write back with consistent indentation; avoid blind string append to reduce breakage.
5. Tell the user what changed and any **manual steps** (start MCP server, set env vars, reload Goose).

### Open questions

- **Canonical paths**: Where Goose stores user `config.yaml` and the skills folder on Linux/macOS/Windows—**must be verified** against current Goose documentation or a quick local experiment before implementing the skill’s shell snippets.
- **Idempotency**: If `extensions.foo` already exists, skip or overwrite—spell out the rule in the skill (demo: “skip and warn”).
- **Security**: Pulling arbitrary YAML from GitHub is acceptable for a trusted demo repo; warn users if you ever expand beyond curated entries.

### Best-practice suggestions (demo)

- Ship **minimal** MCP fragments (only fields you need); mirror keys from `sample_goose_config_dir/config.yaml`.
- For skills, a **copy** into the user skills directory is easier to reason about than symlinks on all OSes.

---

## 4. Implementation order (suggested)

1. Define `catalog/index.json` and one **example** skill + one **example** MCP template so URLs resolve end-to-end.
2. Implement the **discovery** skill against the live raw URL.
3. Implement the **apply** skill with a dry-run mode (“would add …”) before writing, then enable writes for the demo.
4. Document in the repo README: marketplace URL, env vars, and a short **demo script** (user query → discover → apply → restart Goose).

---

## 5. Non-goals (demo)

- Authentication, private GitHub repos, or per-user marketplace state.
- Signing/verification of catalog entries beyond “we trust this repo.”
- Production monitoring, SLAs, or schema versioning beyond a simple `version` field in `index.json`.

---

## 6. Reference: sample config

The checked-in `sample_goose_config_dir/config.yaml` shows:

- **Platform** extensions under `extensions.*` with `type: platform`, `bundled: true`.
- **MCP** extensions with `type: streamable_http`, `uri`, `envs`, `timeout`, etc.

New marketplace MCP entries should follow the **MCP** pattern unless Goose introduces a different transport; the apply skill should map templates to that structure.
