# FigCraft Deep Dive

- **Repository:** [storytold/figcraft](https://github.com/storytold/figcraft)
- **Latest Observed Version:** `0.21.0` (Stage: **Alpha**)
- **License:** MIT OR Apache-2.0 (ArtCraft brand assets excluded)
- **Maturity:** Early Alpha (~53% ready for real work per `ROADMAP.md`)

## Architecture & Tech Stack

- **100% Pure Rust:** `egui` UI framework, `tiny-skia` CPU renderer, `kurbo` geometry, `linesweeper` booleans, `skrifa` + `harfrust` text shaping, `imbl` persistent immutable data structures.
- **Targets:** Native desktop (macOS, Windows, Linux, FreeBSD) and WebAssembly (`apps/figcraft-web`).
- **External Dependencies:** Relies heavily on ~30 internal crates pinned to `storytold/craft-libs` in `Cargo.toml`.
- **Command-First Design:** 400+ commands drive the UI, CLI (`figcraft-cli`), loopback JSON control channel, and MCP server (`crates/mcp`).

## Figma Feature Parity

Per `ROADMAP.md` and `docs/gaps.md`:
- **Strengths (Implemented in Alpha):**
  - Broad feature surface: auto-layout (flex + grid), vector networks, variable-width strokes, components/variants, styles & variables with modes, prototyping (connections, conditionals, HTML export), Motion keyframe timeline, Dev Mode (redlines, measurements, React/Vue/SwiftUI/Compose/Flutter/Android XML), branching/merging, and FigJam-style whiteboards.
  - Self-hosted WASM plugin system (`crates/plugin`).
- **Critical Gaps & Risks (Why it is Alpha):**
  - **`.fig` Import Unproven:** Best-effort `.fig` reader and experimental `.fig` writer exist, but `docs/file-format-parity.md` explicitly notes **"no representative real-world corpus yet"** (a beta blocker).
  - **CPU Canvas:** Uses `tiny-skia` on CPU rather than GPU rendering.
  - **No User Accounts or Auth:** `figcraft-server` (`apps/figcraft-server`) is a single-binary WebSocket server with snapshot+log persistence, share links (edit/comment/view), and 9-character join codes—**no user accounts, teams, permissions, or SSO exist yet** (listed as 42–84 agent-hours away).
  - **High Customization Barrier:** Modifying UI or adding enterprise web auth requires Rust + `egui` expertise.
