# Self-Hosting & Enterprise SSO Guide

If your company's goal is to replace Figma with a self-hosted deployment and wire it into your corporate identity provider (Okta, Microsoft Entra ID, Google Workspace, Keycloak, etc.), here is how each option compares operationally.

---

## 1. Penpot (Lowest Engineering Effort)

- **Deployment:** Official Docker Compose (`docker/images/docker-compose.yaml`) or Kubernetes Helm charts.
  - Services: `penpot-frontend`, `penpot-backend`, `penpot-exporter`, `penpot-admin-console`, `penpot-mcp`, PostgreSQL, Valkey (Redis), optional Mailpit/SMTP and S3.
- **Adding SSO:** **No code changes required.**
  - Enable OIDC in environment flags:
    - Set `PENPOT_FLAGS` to include `enable-login-with-oidc` (and `disable-login-with-password` / `disable-registration` if you want SSO-only).
    - Configure `PENPOT_OIDC_BASE_URI`, `PENPOT_OIDC_CLIENT_ID`, `PENPOT_OIDC_CLIENT_SECRET`, `PENPOT_OIDC_SCOPES`, and attribute mappings (`PENPOT_OIDC_EMAIL_ATTR`, `PENPOT_OIDC_NAME_ATTR`, `PENPOT_OIDC_ROLES_ATTR`).
  - Alternatively, use built-in **LDAP** (`enable-login-with-ldap`) or **GitLab/GitHub/Google** OAuth.

---

## 2. OpenPencil (Moderate Engineering Effort — TypeScript)

- **Deployment:** Docker Compose in `packages/cloud/deploy/compose.self-hosted.yml`.
  - Services: `openpencil` (Hono Node/Bun server + portal), `postgres:17-alpine`, `seaweedfs` (S3-compatible object storage), `mailpit` (or external SMTP).
  - Configured via `openpencil-cloud.toml` + `BETTER_AUTH_SECRET` + `DATABASE_URL` + S3 credentials.
  - Supports setting `deployment.local_editor = false` to require sign-in for all users, and `guest_view = false` / `guest_edit = false` to restrict share links to authenticated members.
- **Adding Corporate OIDC / SAML SSO:** **Requires a small TypeScript change.**
  - Out of the box, `packages/cloud/src/server/auth/social-providers.ts` configures Google, Apple, and GitHub via **`better-auth`**.
  - Because `better-auth` natively supports generic OAuth/OIDC (`genericOAuth` plugin) and SAML/SSO plugins, your TypeScript developers can add Okta/Keycloak/Entra ID in `packages/cloud/src/server/auth/factory.ts` and `social-providers.ts` without touching the canvas engine.

---

## 3. FigCraft (High Engineering Effort — Rust)

- **Deployment:** Single native binary `figcraft-server` (`cargo build --release -p figcraft-server`) behind a TLS reverse proxy (Caddy/nginx) with a local `--data` directory.
- **Adding Corporate SSO:** **Not currently supported; requires building an entire auth layer.**
  - `figcraft-server` has no user table, no session cookies, and no OAuth/OIDC flow. Access is strictly via `server_key` or per-file `share link` / `join code`.
  - Adding company SSO would require either putting an authenticating reverse proxy (e.g., `oauth2-proxy` + Caddy/nginx) in front of the web build (`figcraft-web`) for coarse-grained network access, or building user accounts and JWT/OIDC verification into `apps/figcraft-server` in Rust.
