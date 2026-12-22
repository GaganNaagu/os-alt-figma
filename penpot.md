# Penpot Deep Dive

- **Repository:** [penpot/penpot](https://github.com/penpot/penpot)
- **Latest Observed Version:** `2.21.0`
- **License:** MPL-2.0
- **Maturity:** Production-ready

## Architecture & Tech Stack

- **Backend:** Clojure (`backend/`), PostgreSQL 15+, Valkey/Redis (WebSocket pub/sub & notifications), S3-compatible or local filesystem asset storage.
- **Frontend:** ClojureScript (`frontend/`) + **Rust WASM renderer** (`render-wasm/` using `skia-safe` + WebGL).
- **Supporting Services:** `penpot-exporter` (Node/Playwright-based export service), `penpot-admin-console`, `penpot-mcp` (official MCP server), `media-processor`.

## Figma Feature Parity

- **Strengths:**
  - **Full-lifecycle platform:** Design, Prototyping (triggers, overlays, flows, presentation mode), Comments, Inspect mode (CSS, HTML, SVG), and real-time multiplayer.
  - **CSS-native Auto Layout:** Implements **CSS Flexbox and CSS Grid** directly, making design-to-code translation predictable for web teams.
  - **Design Tokens:** Native W3C-aligned Design Tokens, Themes, Components, and Variants.
  - **Plugins & Webhooks:** Official Plugin API, webhooks, and REST/RPC API with access tokens.
- **Gaps vs. Figma:**
  - **No native `.fig` file import:** Penpot uses `.penpot` archives. Migrating from Figma requires using the **Penpot Exporter plugin for Figma** (one-off migration) or exporting SVG/Tokens Studio JSON (`com.figma` extensions supported in token import).
  - **Desktop App:** Web-first (runs in browser; no official Tauri/native desktop wrapper in the core repo).

## Enterprise & SSO Capabilities (Out of the Box)

Unlike the other two options, Penpot's open-source backend (`backend/src/app/auth/`) already includes:
- **Generic OIDC:** `oidc.clj` (`PENPOT_FLAGS=enable-login-with-oidc`, configurable JWKS, scopes, role/email/name claims).
- **LDAP:** `ldap.clj` (`enable-login-with-ldap` with SSL/StartTLS and custom search queries).
- **OAuth Providers:** GitHub, GitLab, Google.
- **Admin Console:** Dedicated `penpot-admin-console` container in `docker/images/docker-compose.yaml`.
