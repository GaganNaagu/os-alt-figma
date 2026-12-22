# UI/UX Design Readiness & Practical Assessment

This document evaluates whether each open-source alternative can replace Figma for **day-to-day UI/UX design** in a company, what gaps remain, and what engineering tweaks are required to deploy it internally.

---

## Key Questions Answered

### 1. Can any of these tools replicate Figma 100% out of the box?
**No.** None of the three is a 100% 1:1 drop-in clone of Figma with zero differences. However, **Penpot** is the only one that is **production-ready for full end-to-end UI/UX design today** and requires only migration/plugin-porting tweaks rather than building missing core features.

### 2. Which one is best for designing full UI/UX with minimal company tweaks?
**Penpot** (`v2.21.0`). It is the only option that already delivers:
- Full vector/frame UI design, components & variants, and native W3C Design Tokens
- **Interactive UX prototyping** (flows, triggers, overlays, presentation player)
- Developer handoff (Inspect mode: CSS, HTML, SVG) and real-time multiplayer
- Built-in **OIDC SSO, LDAP, OAuth, and Admin Console**
- An **iframe-based UI Plugin API** that allows reusing existing React/Vue plugin frontends

---

## Current Status & UI/UX Capability by Project

### Penpot — `v2.21.0` (Production)
- **UI/UX Design Capability:** **Complete.** Supports the full UI and UX lifecycle (wireframing, high-fidelity UI, design systems, interactive prototyping, comments, and developer inspect).
- **Tweaks Needed for Company Adoption:**
  1. **SSO & Auth:** Configuration-only (enable `login-with-oidc` or `login-with-ldap` in Docker Compose).
  2. **4 Component Libraries:** Export from Figma via the Penpot Exporter plugin into 4 Penpot Shared Libraries; expect minor manual layout cleanup because Penpot uses **CSS Flexbox & CSS Grid** rather than Figma's Hug/Fill model.
  3. **Custom Design System Plugin:** Reuse the plugin's React/Vue/HTML UI and port `figma.*` API calls to `penpot.*` (`library:read` / `library:write`).

### OpenPencil — `v0.19.0-beta.2` (Beta)
- **UI/UX Design Capability:** **Strong for static UI design & design systems; NOT ready for UX prototyping.**
  - Canvas feel, shortcuts, native `.fig` read/write, Figma clipboard copy/paste, Taffy Flex/Grid auto-layout, components/variants/slots, and variables/modes are the closest to Figma.
- **Missing Features / Heavy Tweaks Needed:**
  1. **0% Prototyping:** No click/hover connections, overlays, Smart Animate, or prototype presentation player.
  2. **No In-Editor UI Plugin Host:** No `figma.showUI()` runtime (only headless CLI `eval` scripts). A custom asset plugin must either be retired in favor of OpenPencil's built-in **Component Browser / Playground** or built directly into the Vue 3 editor fork.
  3. **Style Authoring & Branching:** Can apply styles from `.fig`/libraries, but lacks UI to create/edit reusable text/layer styles; branching/merging is not implemented.
  4. **SSO:** Requires adding OIDC/SAML to `better-auth` in TypeScript (`packages/cloud`).

### FigCraft — `v0.21.0` (Alpha, ~53% Ready)
- **UI/UX Design Capability:** **Not ready for reliable company production.**
  - Despite broad feature coverage on paper (prototyping, Dev Mode redlines, auto-layout, components, variables), its own `ROADMAP.md` classifies it as **Alpha (~53% ready for real work)**.
- **Blockers & High-Effort Tweaks:**
  1. **Unproven Fidelity:** `.fig` import has not been validated against a real-world Figma corpus, and tool-by-tool interaction polish against Figma is incomplete.
  2. **CPU Renderer:** Uses `tiny-skia` on CPU instead of a GPU canvas.
  3. **No User Accounts / SSO:** `figcraft-server` currently relies on share-link capability tokens and join codes (no user accounts or teams yet).
  4. **Rust/WASM Plugins Only:** Existing JS/React Figma plugins cannot be reused and require a full rewrite in Rust compiled to `wasm32`.
