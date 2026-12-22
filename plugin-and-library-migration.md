# Design System Plugin & Multi-Library Migration Analysis

**Scenario:** Migrating an internal Figma Design System plugin that serves assets/components (headers, footers, sidebars, navigation menus, etc.) backed by **4 separate Figma component libraries**.

---

## Quick Verdict

| Factor | Penpot | OpenPencil | FigCraft |
|---|---|---|---|
| **Can you migrate the 4 component libraries?** | **Yes** (via Penpot Exporter plugin for Figma → 4 Penpot Shared Libraries) | **Yes, natively** (open the 4 `.fig` files directly and publish as Workspace/Cloud libraries) | **Partial / Alpha** (best-effort `.fig` import, unproven on real-world corpus) |
| **In-editor UI Plugin System?** | **Yes** (iframe-based JS/React/Vue/Angular/Svelte UI + `manifest.json`) | **No** (no `figma.showUI()` plugin host; only headless CLI `eval` scripts + Vue SDK) | **Yes, but Rust/WASM only** (`wasmi` sandbox + JSON-defined `egui` panels) |
| **Can you reuse your Figma plugin's UI code?** | **Yes** (reuse React/Vue/HTML UI; port `figma.*` calls to `penpot.*`) | **No** (unless embedded into the Vue 3 editor codebase itself) | **No** (must rewrite UI in FigCraft's JSON panel spec + Rust/WASM) |
| **Can a plugin access/insert from 4 libraries?** | **Yes** (`library:read` / `library:write` permissions + Shared Libraries) | **N/A** for UI plugins (built-in **Component Browser / Assets** handles multi-library browsing) | **Yes** (API 8 bundles `.figcraft` libraries in `assets/`; API 11 enables server team libraries) |
| **Overall Migration Effort** | **Moderate** (port plugin API calls + migrate 4 libraries via exporter) | **Low for libraries / High for custom plugin UI** (must either use built-in Assets/AI or fork Vue editor) | **High** (full Rust/WASM rewrite + Alpha risk) |

---

## Platform-by-Platform Breakdown

### 1. Penpot (Best Fit if You Need an Interactive In-Editor Plugin UI)

- **4 Component Libraries:**
  - Penpot natively supports **Shared Libraries** across teams and files. You can convert your 4 Figma libraries (header, footer, sidebar, nav menu, etc.) into 4 separate Penpot library files using the **Penpot Exporter plugin for Figma**, then connect all 4 libraries to any project file.
  - *Note:* Expect some manual layout cleanup after export because Figma Auto Layout translates to Penpot's CSS Flexbox/Grid model.
- **Migrating Your Company Plugin:**
  - Penpot's plugin architecture (`docs/plugins/create-a-plugin.md`, `getting-started.md`) runs your plugin UI inside an iframe using **React, Vue, Angular, Svelte, or plain JS/TS**, styled with `@penpot/plugin-styles` and typed with `@penpot/plugin-types`.
  - **Compatibility:** Figma plugins do **not** run unmodified (`docs/plugins/faq.md`). You cannot use `figma.*` globals; you must rewrite the canvas/library calls to `penpot.*` (with `library:read` / `library:write` permissions in `manifest.json`).
  - **Reuse Advantage:** Because it is web-based (HTML/JS/iframe), you can **keep your existing plugin's frontend UI** and only adapt the API bridge layer, then host the plugin internally on your own server.

---

### 2. OpenPencil (Best Library Migration, No In-Editor UI Plugin Host)

- **4 Component Libraries:**
  - **Zero-friction import:** OpenPencil reads `.fig` files natively (605-definition Kiwi codec). You can open your 4 Figma library `.fig` files directly, publish each (`Assets → Manage libraries → Publish library` or `open-pencil libraries publish`), and consume all 4 across Workspace/Cloud documents.
  - Includes a built-in **Component Browser (`View → Components…`)** with live interactive **Playground** previews, variant matrices, and **Manage libraries → Updates** diff reviews.
- **Migrating Your Company Plugin:**
  - **Critical Limitation:** OpenPencil does **not** have an in-editor interactive UI plugin runtime (`figma.showUI()`). Its Figma Plugin API (`figma.currentPage`, etc.) is currently used for **headless JavaScript scripting** via the CLI (`open-pencil eval`) and automation (`packages/docs/user-guide/coming-from-figma.md`, `figma-compatibility.md`).
  - **Options if you choose OpenPencil:**
    1. **Replace the plugin with built-in features:** If your plugin mainly browses, previews, and inserts components from the 4 libraries, OpenPencil's native **Assets panel + Component Browser + Playground** (or **AI chat / MCP server**) may eliminate the need for the plugin altogether.
    2. **Embed into the editor:** Because OpenPencil is MIT-licensed **TypeScript + Vue 3** (`src/` and `packages/vue`), your developers can build your company's asset picker directly as a native Vue panel/tab inside your self-hosted fork.

---

### 3. FigCraft (Rust/WASM Plugins + Bundled Libraries, Alpha)

- **4 Component Libraries:**
  - Supports local `.figcraft` libraries and team libraries hosted on `figcraft-server`, with best-effort `.fig` import (not yet verified on a real-world Figma corpus).
- **Migrating Your Company Plugin:**
  - **No JS/HTML plugins:** FigCraft runs **WebAssembly (`wasmi`)** plugins only—no DOM, no React/Vue, no `figma.*` API.
  - **Native Library Bundling (API 8 / API 11):** A FigCraft plugin can bundle `.figcraft` library files in its `assets/` folder (`permissions.libraries`) and enable/place them via `library.add` and `library.place`, or enable server-hosted team libraries, with floating or docked sidebar panels rendered via `egui` from a JSON spec (`docs/plugins.md`).
  - **Migration Cost:** Requires rewriting your entire plugin from TypeScript/React into **Rust compiled to `wasm32`**, in addition to FigCraft still being Alpha.

---

## Recommendation for Your Use Case

1. **If your custom plugin has specialized business logic/UI that designers rely on daily → Choose Penpot.**
   - Porting the API bridge from `figma.*` to `penpot.*` while keeping your React/Vue plugin UI is far faster than rebuilding in Rust (FigCraft) or forking an editor (OpenPencil), and Penpot already gives you OIDC/LDAP SSO + Prototyping + 4 Shared Libraries.
2. **If your plugin is essentially a "component browser / inserter" for those 4 libraries (and you don't need Prototyping) → Evaluate OpenPencil.**
   - Native `.fig` import for all 4 libraries + built-in Component Playground may let you retire the custom plugin entirely, or embed a custom Vue 3 panel directly in your fork.
