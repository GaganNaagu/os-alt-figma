# License Analysis & Legal Risk Breakdown

> **Note:** This document summarizes the license texts and repository notices for engineering and procurement cross-checking. It is not formal legal counsel.

All three projects use OSI-approved open-source licenses that permit **commercial use, internal company self-hosting, and private modification**. However, they differ significantly in **copyleft triggers, patent protections, attribution requirements, and non-code asset exclusions**.

---

## Executive Comparison

| Dimension | Penpot (**MPL-2.0**) | OpenPencil (**MIT + Apache-2.0**) | FigCraft (**MIT OR Apache-2.0**) |
|---|---|---|---|
| **License Type** | Weak (file-level) copyleft | Permissive (split by component) | Dual permissive (you choose) |
| **Internal Company Self-Hosting** | Allowed, no source disclosure | Allowed, no source disclosure | Allowed, no source disclosure |
| **Distributing Modified App Externally** | Modified MPL files must be disclosed under MPL-2.0; new separate files can be proprietary | Allowed even as closed-source (must keep copyright/license/NOTICE) | Allowed under chosen license (must keep copyright/license/NOTICE) |
| **Express Patent Grant** | Yes (Section 2.1(b)) + retaliation | **Apache-2.0** (Cloud): Yes; **MIT** (Editor): No | Yes if you choose **Apache-2.0**; No if **MIT** |
| **Trademark / Brand Exclusion** | Trademarks not granted | Trademarks not granted | **Explicitly excluded** (`docs/brand/` is proprietary) |

---

## 1. Penpot — Mozilla Public License 2.0 (MPL-2.0)

- **Source:** [`penpot/LICENSE`](https://github.com/penpot/penpot/blob/main/LICENSE)

### What It Allows
- **Commercial & Internal Use:** Free to run internally for your entire company, build commercial products with it, and modify any part of the codebase.
- **Private Internal Modifications:** You can add internal SSO/auth tweaks, custom integrations, or branding on your **internal self-hosted server** without publishing your changes.
- **Combining with Proprietary Code ("Larger Work"):** You can combine MPL-2.0 files with separate, newly created proprietary files (or plugins/services) in a Larger Work.
- **Patent Protection:** Contributors grant you a royalty-free patent license for their contributions (Section 2.1(b)).

### What It Restricts / Requires
- **File-Level Copyleft on Distribution:** If you **distribute** Executable Form (e.g., ship a modified Penpot desktop/container build or SaaS product to external customers/third parties—*note: pure internal company use or standard network SaaS without distributing Executable Form does not trigger distribution, unlike AGPL-3.0*), you **must**:
  1. Make the source code of any **modified MPL-2.0 files** available under MPL-2.0 (Section 3.1 / 3.2).
  2. Inform recipients how to obtain that source code.
  3. Keep all existing copyright/MPL-2.0 notices intact.
- **Patent Retaliation:** If you sue any contributor claiming Penpot infringes your patents, your patent license under MPL-2.0 terminates.

### What Cannot Be Done
- You **cannot** relicense modified existing Penpot files under a proprietary license or strip MPL-2.0 headers from them.
- You **cannot** use Penpot/Kaleidos trademarks to imply endorsement of your modified fork.

### Potential Legal / Operational Issues for a Company
- **Accidental External Distribution:** If you ever decide to package and distribute a modified Penpot client/server to external contractors, clients, or subsidiaries (outside your legal entity/common control under Section 1.14), you must publish the source of every existing MPL-2.0 file you edited.
- **Workaround:** Keep company-specific proprietary code in **separate new files**, external microservices, or **Penpot Plugins** (which run separately via the Plugin API and do not modify MPL-2.0 source files).

---

## 2. OpenPencil — MIT (Editor/Core) + Apache-2.0 (Cloud)

- **Sources:** [`open-pencil/LICENSE`](https://github.com/open-pencil/open-pencil/blob/main/LICENSE), [`REUSE.toml`](https://github.com/open-pencil/open-pencil/blob/main/REUSE.toml), [`packages/cloud/LICENSE`](https://github.com/open-pencil/open-pencil/blob/main/packages/cloud/LICENSE)
- **Scope Split (`REUSE.toml`):**
  - **MIT:** Editor (`src/`), scene graph, `.fig` Kiwi codec, CLI, MCP, Vue SDK, and Cloud client/contract protocol (`packages/cloud/src/contract/**`, `client/**`).
  - **Apache-2.0:** OpenPencil Cloud server, portal, relay, and admin (`packages/cloud/**`, `src/cloud/**`, `pages/cloud.html`, etc.).

### What It Allows
- **Full Permissive Use:** Use, modify, self-host, sublicense, and even **distribute closed-source/proprietary forks** of both the editor and the cloud server.
- **Patent Protection (Cloud / Apache-2.0):** Contributors to the Apache-2.0 Cloud codebase grant an explicit patent license (Section 3).

### What It Restricts / Requires
- **Attribution & Notices:** In any redistributed source or binary, you must retain the original copyright notices, `LICENSE` texts, and (for Apache-2.0 parts) any `NOTICE` file.
- **Change Notices (Apache-2.0 Section 4(b)):** If you modify Apache-2.0 files (`packages/cloud/**`) and redistribute them, you must add prominent notices in the modified files stating that you changed them.
- **Patent Retaliation (Apache-2.0 Section 3):** Filing a patent lawsuit alleging OpenPencil Cloud infringes your patent terminates your Apache-2.0 patent grant.

### What Cannot Be Done
- You **cannot** remove copyright notices, license texts, or `NOTICE` attributions.
- You **cannot** hold the authors liable or claim warranty ("AS IS").
- You **cannot** use the authors' or OpenPencil's names/trademarks for endorsement (Apache-2.0 Section 6).

### Potential Legal / Operational Issues for a Company
- **No Express Patent Grant on MIT Editor:** Unlike Apache-2.0 or MPL-2.0, the **MIT** license on the core editor has **no explicit patent grant clause** (only implied patent rights, if any).
- **REUSE Compliance Complexity:** Because the repo mixes MIT and Apache-2.0 per file path (`REUSE.toml`), if you redistribute a custom build, your legal/compliance team should track which files are MIT vs. Apache-2.0 so `NOTICE` and modification notices are properly handled.
- **`.fig` Format Ecosystem Risk (Non-License):** OpenPencil's `.fig` Kiwi codec is clean-room reverse-engineered; while legal for interoperability in most jurisdictions, proprietary format changes by Figma can break compatibility without notice.

---

## 3. FigCraft — MIT OR Apache-2.0 (Code) + Proprietary Brand Assets

- **Sources:** [`Cargo.toml`](https://github.com/storytold/figcraft/blob/main/Cargo.toml), [`LICENSE-MIT`](https://github.com/storytold/figcraft/blob/main/LICENSE-MIT), [`LICENSE-APACHE`](https://github.com/storytold/figcraft/blob/main/LICENSE-APACHE), [`NOTICE`](https://github.com/storytold/figcraft/blob/main/NOTICE)

### What It Allows
- **Dual-License Choice:** You may elect to use the Rust codebase under **either** MIT **or** Apache-2.0 (choosing **Apache-2.0** is generally better for companies due to the explicit patent grant).
- **Permissive Modification & Distribution:** Self-host, modify, or redistribute under the terms of your chosen license.

### What It Restricts / Requires
- **Chosen License Terms:** Same attribution, `NOTICE` retention, and change-marking rules as MIT or Apache-2.0 above.
- **Font Licenses:** Optional release builds using `craft-fonts` embed fonts (such as Inter and Noto Sans) under **SIL Open Font License 1.1 (OFL 1.1)**, whose license texts must be preserved if distributed.

### What Cannot Be Done
- **Brand Assets Are NOT Open Source:** Per `NOTICE`, the ArtCraft name, wordmark, and logos in `docs/brand/` (`docs/brand/LICENSE-brand.txt`) are **proprietary trademarks** and **cannot** be used, redistributed, or re-licensed under MIT/Apache-2.0.
- **No Liability / Warranty / Endorsement:** Standard MIT/Apache-2.0 prohibitions.

### Potential Legal / Operational Issues for a Company
- **Accidental Trademark Infringement:** If you build internal/external installers from the repo, you **must replace** the ArtCraft logos/branding in `docs/brand/` to avoid trademark issues.
- **External Git Dependencies (`storytold/craft-libs`):** `Cargo.toml` pulls ~30 internal crates from `https://github.com/storytold/craft-libs` by git commit hash. Any company compliance audit must also scan `craft-libs` and all transitive Cargo crate licenses (`cargo-deny` is configured in the repo).
- **SIL OFL 1.1 Font Bundling:** If you distribute builds with `craft-fonts`, OFL 1.1 prohibits selling the fonts by themselves (bundling with the app is allowed as long as OFL notices are included).

---

## Summary Recommendation for Company Legal / Compliance

1. **Lowest Legal Friction for Custom Forks / Redistribution:** **OpenPencil** (purely permissive MIT + Apache-2.0, no copyleft).
2. **Best Balance of Patent Safety + Enterprise Readiness:** **Penpot** (MPL-2.0 is completely safe for internal company self-hosting; just keep custom company logic in separate files or plugins if you ever distribute binaries externally).
3. **Watch-out on FigCraft:** Strip `docs/brand/` assets if building/distributing internally, and audit `storytold/craft-libs`.
