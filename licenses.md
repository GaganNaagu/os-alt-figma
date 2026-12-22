# License Analysis & Legal Comparison

All three projects use OSI-approved open-source licenses that permit **commercial use, internal company self-hosting, and private modification**. However, they differ in copyleft obligations, patent grants, and asset exclusions.

---

## Summary Table

| Project | License(s) | Category | Internal Self-Hosting | Modifying for Internal SSO | Distributing Modified Binary | Express Patent Grant |
|---|---|---|---|---|---|---|
| **Penpot** | **MPL-2.0** | Weak (file-level) copyleft | Allowed, no source disclosure | Allowed, no source disclosure if not distributed | Modified MPL files must stay MPL-2.0; new files can be proprietary | Yes (with retaliation) |
| **OpenPencil** | **MIT** (Editor/Core) + **Apache-2.0** (Cloud) | Permissive | Allowed, no source disclosure | Allowed, no source disclosure | Allowed (even closed-source); keep notices/LICENSE | Yes on Cloud (`Apache-2.0`); No on Editor (`MIT`) |
| **FigCraft** | **MIT OR Apache-2.0** (Code) | Dual permissive | Allowed, no source disclosure | Allowed, no source disclosure | Allowed under chosen license; **brand logos excluded** | Yes if choosing Apache-2.0 |

---

## Detailed Breakdown

### 1. Penpot — Mozilla Public License 2.0 (MPL-2.0)
- **Source:** [`LICENSE`](https://github.com/penpot/penpot/blob/main/LICENSE)
- **How it works:**
  - MPL-2.0 is a **file-level weak copyleft** license (unlike GPL/AGPL, which are project-wide/network copyleft).
  - **Self-hosting (SaaS / Intranet):** Running Penpot internally for employees does **not** count as distribution of Executable Form, so you are **not** required to publish internal modifications.
  - **If you distribute Executable Form externally:** Any *existing* MPL-2.0 files that you modified must have their source code made available under MPL-2.0. However, you can combine MPL-2.0 code with separate, newly written proprietary files in a "Larger Work".
  - **Patents:** Includes an explicit patent grant from contributors and a patent retaliation clause (Section 2.1(b)).
- **Company Suitability:** **Strong.** Completely safe for internal deployment and custom integrations.

### 2. OpenPencil — MIT (Editor/Core) + Apache-2.0 (Cloud)
- **Source:** [`LICENSE`](https://github.com/open-pencil/open-pencil/blob/main/LICENSE), [`REUSE.toml`](https://github.com/open-pencil/open-pencil/blob/main/REUSE.toml), [`packages/cloud/LICENSE`](https://github.com/open-pencil/open-pencil/blob/main/packages/cloud/LICENSE)
- **How it splits:**
  - **MIT:** Covers the editor (`src/`), scene graph, `.fig` Kiwi codec, CLI, MCP server, Vue SDK, and the Cloud client/contract protocol (`packages/cloud/src/contract/**`, `client/**`).
  - **Apache-2.0:** Covers OpenPencil Cloud's server, relay, portal, and administration (`packages/cloud/**`, `src/cloud/**`, etc.).
- **What this means:**
  - **MIT** lets you use, modify, self-host, and distribute (even as closed-source) with only one requirement: retain the copyright notice and license text. It has no express patent grant.
  - **Apache-2.0** provides the same permissive rights **plus** an explicit patent license grant from contributors (with termination on patent litigation) and requires preserving `NOTICE` files and marking modified files if redistributed.
- **Company Suitability:** **Maximum legal flexibility.** Zero copyleft obligations even if you distribute a custom internal desktop build or fork.

### 3. FigCraft — MIT OR Apache-2.0 (Dual-Licensed Code)
- **Source:** [`Cargo.toml`](https://github.com/storytold/figcraft/blob/main/Cargo.toml), [`LICENSE-MIT`](https://github.com/storytold/figcraft/blob/main/LICENSE-MIT), [`LICENSE-APACHE`](https://github.com/storytold/figcraft/blob/main/LICENSE-APACHE), [`NOTICE`](https://github.com/storytold/figcraft/blob/main/NOTICE)
- **How it works:**
  - You may choose either **MIT** or **Apache-2.0** for the Rust codebase (choosing Apache-2.0 gives enterprise patent protection).
  - **Important Trademark / Asset Caveat (`NOTICE`):** The ArtCraft name, wordmark, and logos in `docs/brand/` are **not open source** and are excluded from the code license. Optional `craft-fonts` release builds also bundle fonts under **SIL OFL 1.1**.
- **Company Suitability:** Permissive for the code itself; strip ArtCraft branding if redistributing internally.
