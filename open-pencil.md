# OpenPencil Deep Dive

- **Repository:** [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil)
- **Latest Observed Version:** `0.19.0-beta.2`
- **License:** MIT (Editor, CLI, MCP, SDK, Cloud client/contract) + Apache-2.0 (Cloud server & portal)
- **Maturity:** Active Beta

## Architecture & Tech Stack

- **Editor / Core:** TypeScript + Vue 3 + Vite + **CanvasKit (Skia WASM)** for rendering + **Taffy WASM** for Flexbox/CSS Grid layout.
- **Desktop App:** Tauri v2 (Rust shell, ~20 MB installers for macOS, Windows, Linux) + PWA web app.
- **Cloud Server (`packages/cloud`):** Hono (Node 22+ / Bun), PostgreSQL, S3-compatible object storage (e.g., SeaweedFS/Garage/AWS S3), `better-auth`, SMTP.
- **Extensibility:** Headless Vue SDK (`packages/vue`), CLI (`@open-pencil/cli`), MCP server (`@open-pencil/mcp`), and Figma-compatible Plugin API (`eval`).

## Figma Feature Parity

According to OpenPencil's own feature matrix (`packages/docs/reference/figma-compatibility.md`, 130/156 items addressed):
- **Strengths:**
  - **Native `.fig` Compatibility:** Full Kiwi binary codec (605 schema definitions, ~590 `NodeChange` fields). Opens and writes `.fig` files, and supports copy/paste directly to and from Figma via system clipboard. Also imports `.sketch` and `.pen`.
  - **Core Design Tools:** Frames, sections, vector networks, boolean ops, corner smoothing (squircle), gradients (linear/radial/angular/diamond), effects, variable fonts, OpenType features, CJK/RTL text, Taffy auto-layout & CSS Grid.
  - **Components & Variables:** Components, component sets/variants, overrides, variables (color/number/string/boolean) with modes and aliases.
  - **AI & Developer Workflows:** 100+ built-in AI chat tools (BYOK), coding agent integration (Claude Code, Codex, Gemini CLI), Tailwind v4 / JSX / Vue / React code export, design linting, and XPath node querying.
- **Critical Gaps:**
  - **Prototyping (0%):** Connections, triggers, overlays, Smart Animate, scroll behavior, and presentation mode are **not implemented**.
  - **Branching & Merging:** Not implemented.
  - **Style Authoring UI:** Can apply named styles from `.fig`/libraries, but lacks UI to create/edit reusable text/layer styles.
  - **Dev Mode:** Has a Code tab and Ready-for-dev statuses, but no redline distance-measurement inspect mode or mobile native codegen (Swift/Kotlin/Compose).

## Collaboration & Auth

- **Peer-to-Peer:** Serverless WebRTC rooms via Yjs + Trystero (cursors, presence, follow mode, voice).
- **OpenPencil Cloud (`packages/cloud`):** Self-hostable multi-user workspace server with immutable S3 document revisions, share links, and `better-auth` (Email/Password, Passkeys, 2FA/TOTP, Device Auth, Google/Apple/GitHub OAuth).
