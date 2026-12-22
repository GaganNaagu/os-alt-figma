# Open-Source Figma Alternatives: Technical & Licensing Evaluation

An in-depth evaluation of three open-source, self-hostable alternatives to Figma for company-wide adoption, focusing on **Figma feature parity**, **production maturity**, **self-hosting & SSO extensibility**, and **licensing**.

## Evaluated Repositories

| Project | Repository | Version / Stage (as of Dec 2026) | License |
|---|---|---|---|
| **Penpot** | [penpot/penpot](https://github.com/penpot/penpot) | `v2.21.0` (Production) | MPL-2.0 |
| **OpenPencil** | [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil) | `v0.19.0-beta.2` (Beta) | MIT (Editor/Core) + Apache-2.0 (Cloud) |
| **FigCraft** | [storytold/figcraft](https://github.com/storytold/figcraft) | `v0.21.0` / Alpha (~53% ready) | MIT OR Apache-2.0 (Brand assets excluded) |

---

## Executive Summary

- **Best for Immediate Company Rollout → [Penpot](./penpot.md)**
  - Most mature and battle-tested self-hosted platform.
  - Already ships **OIDC SSO, LDAP, OAuth, an Admin Console, real-time multiplayer, prototyping, Design Tokens, and CSS Flex/Grid** in its open-source Docker Compose stack.
  - **Main trade-off:** Does not natively open `.fig` files (requires the Penpot Exporter plugin in Figma for migration). Core codebase is Clojure/ClojureScript + Rust WASM.

- **Best for Native `.fig` Compatibility & TypeScript Customization → [OpenPencil](./open-pencil.md)**
  - Reads and writes `.fig` files natively (Kiwi binary codec) and supports Figma clipboard copy/paste.
  - Built with **TypeScript + Vue 3 + CanvasKit (Skia WASM) + Hono + `better-auth` + PostgreSQL + S3**, making custom OIDC/SSO and internal tooling straightforward for web engineers.
  - **Main trade-off:** Currently in beta, and **Prototyping is 0% implemented** (no click/hover flows, overlays, or presentation player yet).

- **Not Ready for Production Adoption → [FigCraft](./figcraft.md)**
  - Explicitly in **Alpha** (~53% ready for real work per its own roadmap).
  - `.fig` import has not yet been validated against a real-world Figma file corpus, the canvas uses a CPU renderer (`tiny-skia`), and `figcraft-server` currently has **no user accounts, teams, or SSO** (only capability tokens and join codes).

---

## Side-by-Side Comparison

| Capability | Penpot | OpenPencil | FigCraft |
|---|---|---|---|
| **Maturity** | Production (`2.21.0`) | Beta (`0.19.0-beta.2`) | Alpha (~53% ready) |
| **Primary Stack** | Clojure, ClojureScript, Rust WASM | TypeScript, Vue 3, CanvasKit WASM, Tauri v2 | 100% Rust (`egui`, `tiny-skia`), WASM |
| **Native `.fig` Read/Write** | No (Figma Exporter plugin) | Yes (Kiwi codec + clipboard) | Best-effort read / experimental write |
| **Prototyping** | Yes (full flows & player) | **No** (not implemented) | Yes (flows, conditionals, HTML export) |
| **Auto Layout** | CSS Flexbox & CSS Grid | Taffy WASM (Flexbox & Grid) | Custom Rust Flex & Grid |
| **Components & Variants** | Yes | Yes | Yes |
| **Variables / Design Tokens** | Native Design Tokens (W3C) | Variables & Modes (no style editor UI) | Variables, Modes & Local/Team Libraries |
| **Dev Mode / Handoff** | Inspect (CSS, HTML, SVG) | Code tab (JSX, HTML, Vue, React, Tailwind) | Dev Mode (redlines, React, Vue, SwiftUI, Compose, Flutter) |
| **Real-Time Collaboration** | WebSocket server (PostgreSQL + Valkey) | WebRTC P2P (Yjs) + Cloud server | `figcraft-server` WebSocket (in-memory + log) |
| **Built-in Auth / SSO** | OIDC, LDAP, GitHub, GitLab, Google | `better-auth` (Passkeys, 2FA, Google/Apple/GitHub) | None (share-link tokens & join codes) |
| **AI / MCP / Plugins** | MCP server + **Full UI Plugin API** (iframe JS/React/Vue) | BYOK AI chat + MCP + headless `eval` scripts (**no UI plugin host**) | MCP server + CLI + **Rust/WASM plugin SDK** |
| **Multi-Library Support** | **Yes** (Shared Libraries + `library:read/write` plugin API) | **Yes** (native `.fig` Workspace/Cloud libraries + Component Browser) | **Partial** (local/server `.figcraft` libraries; `.fig` unproven) |

---

## Documentation Structure

- **[UI/UX Design Readiness & Practical Assessment](./ui-ux-readiness.md)** — Current status of each option, whether it can replace Figma for full UI/UX design, and required company tweaks.
- **[Licenses & Legal Comparison](./licenses.md)** — Detailed breakdown of MPL-2.0, MIT, and Apache-2.0 for internal self-hosting, custom SSO modifications, and distribution.
- **[Plugin & 4-Library Design System Migration](./plugin-and-library-migration.md)** — Migrating a custom Figma design-system plugin and 4 component libraries (header, footer, sidebar, nav menu, etc.).
- **[Penpot Deep Dive](./penpot.md)** — Architecture, Figma parity, auth/OIDC/LDAP, and deployment.
- **[Penpot: Free Self-Hosted vs. Enterprise & Build-vs-Buy](./penpot-enterprise-vs-diy.md)** — Breakdown of free vs. \$25/seat Enterprise features, DIY effort estimates, and break-even math.
- **[OpenPencil Deep Dive](./open-pencil.md)** — Architecture, `.fig` compatibility matrix, gaps, and Cloud stack.
- **[FigCraft Deep Dive](./figcraft.md)** — Architecture, alpha limitations, `figcraft-server`, and parity status.
- **[Self-Hosting & Enterprise SSO Guide](./self-hosting-and-sso.md)** — Deployment topology and how to wire company SSO in each option.
