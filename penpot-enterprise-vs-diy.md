# Penpot: Free Self-Hosted vs. Paid Enterprise & Build-vs-Buy Analysis

A breakdown of what is already included in Penpot's free open-source self-hosted edition, what Penpot's paid Self-Host Enterprise tier (\$25/member/month per [penpot.app/pricing/self-host](https://penpot.app/pricing/self-host)) adds, and whether a company with developers should build/configure those features in-house or buy the subscription.

---

## 1. What Is Already Built Into Free Open-Source Penpot (\$0 / forever)

Per Penpot's source code (`backend/src/app/auth/`, `docker/images/docker-compose.yaml`) and pricing page:

- **Unlimited users, teams, and files** with full control over data and infrastructure.
- **All core UI/UX design, prototyping, design tokens, plugins, and MCP features.**
- **Global OIDC SSO** (`backend/src/app/auth/oidc.clj`, enabled via `PENPOT_FLAGS=enable-login-with-oidc`):
  - Compatible with Okta, Microsoft Entra ID, Google Workspace, Keycloak, Authentik, etc.
  - Supports `PENPOT_OIDC_BASE_URI`, `PENPOT_OIDC_CLIENT_ID`, `PENPOT_OIDC_CLIENT_SECRET`, `PENPOT_OIDC_SCOPES`, `PENPOT_OIDC_ROLES`, and attribute mapping (`PENPOT_OIDC_EMAIL_ATTR`, `PENPOT_OIDC_NAME_ATTR`, `PENPOT_OIDC_ROLES_ATTR`).
- **LDAP / Active Directory** (`backend/src/app/auth/ldap.clj`, `enable-login-with-ldap` with SSL/StartTLS).
- **OAuth Providers:** Built-in GitHub, GitLab, and Google login.
- **Team & File Permissions:** Owner, Admin, Editor, and Viewer roles; personal access tokens; webhooks; and an internal `audit_log` PostgreSQL subsystem (`backend/src/app/loggers/audit.clj`).

---

## 2. What Paid Self-Host Enterprise (\$25 / member / month) Adds

Penpot's commercial Enterprise tier integrates with Kaleidos's **Nitrate / Admin Console** (`backend/src/app/nitrate`, `penpot-admin-console`) to provide:

- **Centralized Admin Console** with **multi-organization management** and **per-organization SSO** UI
- **SAML SSO** & advanced identity/user/team governance
- **Audit logs UI & ingestion**
- **Extended history:** 180-day autosaved versions and deleted file recovery
- **Plugins Allowlist** support (including Agentic AI)
- **Exclusive early access** to upcoming features and **commercial vendor SLA / support**

---

## 3. DIY Effort Estimate (Free Tier + In-House Engineering)

To replicate the practical benefits of Enterprise without paying \$25/member/month—and **without forking Penpot's Clojure core** so upgrades stay a simple Docker image bump:

| Enterprise Feature | Need to Code Core Penpot? | Estimated Effort (1 Dev) | Recommended Implementation |
|---|---|---|---|
| **SSO (OIDC / LDAP / SAML)** | **No** (Config only) | **0.5 – 2 days** | Use built-in `enable-login-with-oidc` / `enable-login-with-ldap`. If SAML 2.0 is required, place Keycloak or Authentik in front as an OIDC-to-SAML bridge. |
| **180-Day History & Deleted File Recovery** | **No** (Config + Backups) | **1 – 3 days** | Tune Penpot retention/GC settings and run automated daily PostgreSQL + S3/volume snapshots. |
| **Plugins Allowlist** | **Minimal** (Proxy rule) | **1 – 3 days** | Enforce allowed plugin manifest URLs at the reverse proxy (Nginx/Traefik) so only your internal plugin server is reachable. |
| **Audit Logs** | **Minimal** (Log forwarding) | **2 – 5 days** | Stream Penpot's existing PostgreSQL `audit_log` table (plus reverse-proxy and IdP logs) to Grafana/ELK/SIEM. |
| **Multi-Org Admin Console** | **Skip** (Usually unnecessary) | **4 – 8+ weeks** (if rebuilt) | Only needed for managing *multiple separate organizations*. A single company is already served by Penpot's free Teams, Projects & Roles. |
| **4-Library Design System Plugin** | **Yes** (Port API calls) | **1 – 2 weeks** | Keep your existing React/Vue plugin UI; port `figma.*` calls to `penpot.*` (`library:read` / `library:write`). |

---

## 4. Cost Comparison: Build/Configure vs. Buy Subscription

| Company Size | Penpot Enterprise Cost (\$25/seat/mo) | DIY (Free Tier + ~2–3 Weeks Dev Setup) | Break-Even Point |
|---|---|---|---|
| **10 seats** | \$250/mo (**\$3,000/yr**) | ~\$2,000–\$4,000 one-time dev effort + ~\$50–\$100/mo hosting | ~12–16 months |
| **25 seats** | \$625/mo (**\$7,500/yr**) | Same one-time dev effort | **~5–6 months** |
| **50 seats** | \$1,250/mo (**\$15,000/yr**) | Same one-time dev effort | **~2.5–3 months** |
| **100 seats** | \$2,500/mo (**\$30,000/yr**) | Same one-time dev effort | **~1–1.5 months** |

---

## Decision Rule

- **Choose Free Self-Hosted + DIY Tweaks (Best for 15+ seats):** Saves \$4,500–\$30,000+/year forever, pays back the 2–3 weeks of setup/plugin-porting within a few months, and remains easy to upgrade as long as customizations live in env config, reverse-proxy rules, IdP bridges, and plugins rather than a forked Clojure backend.
- **Choose Paid Enterprise (\$25/seat/mo) ONLY if:** You have **< 10 seats** (where subscription cost is cheaper than developer time), or your legal/compliance team strictly requires a **commercial vendor SLA**, multi-organization isolation, or an out-of-the-box audit-log UI.
