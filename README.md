# gPlatform — As-Is (C4)

High-level architecture of the current **single-tenant** setup: one public **gSite** running on a single **gPlatform** instance. The platform serves web games and provides a backoffice for player management.

## Diagrams

- **C1 — Context (as-is):**  
  [as-is/c1-context.mermaid](./as-is/c1-context.mermaid) ![as-is/c1-context.svg](./as-is/c1-context.svg)

- **C2 — Container (as-is):**  
  [as-is/c2-container.mermaid](./as-is/c2-container.mermaid) ![as-is/c2-container.svg](./as-is/c2-container.svg)

- **ER Diagram (as-is):**  
  [as-is/entity-relation.mermaid](./as-is/entity-relation.mermaid) ![as-is/entity-relation.svg](./as-is/entity-relation.svg)

## Overview (as-is)

- **gSite:** single public site where players play and admins manage content.
- **gPlatform:** web UIs (games, backoffice) and APIs; core services include **Auth**, **Accounts**, **Games**, **Billing**.
- **Edge Gateway:** combined load balancer + API gateway handling inbound traffic and routing to services.
- **Data:** relational **SQL DB** for metadata/transactions; **Object Storage** as the origin for game assets (served via **CDN**).
- **Integrations:** payment provider (Billing → Payments).

**ER overview:** Minimal core only — `USER`, `GAME`, `GAME_SESSION`. A user plays a game via a game session; sessions record start/finish timestamps and score. User holds `email`/`password_hash`; game holds `code`/`title`/`asset_url` and `active`.

## Assumptions (as-is)

- User uniqueness is **email** (single-tenant).
- Caching and telemetry are intentionally **omitted** in this simplified C2.
- **CDN** is cache/delivery; **Object Storage** is the authoritative source of assets.

---

# gPlatform — To-Be (SaaS, Multi-Tenant)

High-level target where **multiple companies** run their own domains on a **shared** gPlatform.

## Diagrams (to-be)

- **C1 — Context (to-be):**  
  [to-be/c1-context.mermaid](./to-be/c1-context.mermaid) ![to-be/c1-context.svg](./to-be/c1-context.svg)

- **C2 — Container (to-be):**  
  [to-be/c2-container.mermaid](./to-be/c2-container.mermaid) ![to-be/c2-container.svg](./to-be/c2-container.svg)

- **ER — Multi-tenant model (to-be):**  
  [to-be/entity-relation.mermaid](./to-be/entity-relation.mermaid) ![to-be/entity-relation.svg](./to-be/entity-relation.svg)

## Overview (to-be)

- **Custom domains per company:** each company uses its own domain(s) (e.g., `cool-games.com`, `luck-games.co.uk`) pointing to the platform edge.
- **Host-based routing:** Edge resolves `Host` → `tenant_id` using a **Tenant Service** (domain mapping) and attaches tenant context to downstream calls.
- **Tenant-aware services:** Auth/Accounts/Games/Billing enforce tenant isolation on reads/writes.
- **Assets delivery:** CDN serves tenant domains; **Object Storage** holds versioned assets under tenant-specific prefixes/buckets.

## Assumptions (to-be)

- **Data isolation:** every row in shared stores carries `tenant_id`; queries must filter by it.
- **Domain ownership & TLS:** domains are verified (DNS TXT) and certificates issued automatically (ACME) per domain.
- **Uniqueness:** user uniqueness becomes **(tenant_id, email)**; games **(tenant_id, code)**; domains are unique per platform (or per tenant per policy).
- **Cookies/Tokens:** scoped to the company domain and **bind** to `tenant_id` in token/session payloads; cross-tenant reuse is rejected.

---

# Solution

**1) How can each company serve games from its own domain?**  
Use **host-based routing** at the Edge (see *to-be C1/C2*). Map `Host` → `tenant_id` via a Tenant Service, attach tenant context to all requests, and serve assets via CDN on the company’s custom domain with Object Storage as the origin.

**2) What needs to change in the users table?**  
Adopt a tenant key (see *to-be ER*): add `tenant_id` (FK to `TENANT`) and change uniqueness to **UNIQUE(tenant_id, email)**. Add supporting index `(tenant_id, email)` for login.

**3) How to ensure login on one domain doesn’t grant access to another?**  
Make sessions/tokens **tenant-bound** (see *to-be C2*): include `tenant_id` in the token/session and, on each request, **validate that token.tenant_id matches the tenant resolved from the `Host`**. Cookies are set for the company domain only, preventing cross-domain reuse.

---

## Further Development possibilities

1. Enforce a **tenant context** in code + add indexes `(tenant_id, …)` → enable **Row-Level Security (RLS)** for reads/writes.
2. Move assets to **bucket-per-tenant** and issue **separate CDN custom domains** per tenant.
3. For large customers, adopt **schema-per-tenant** and prepare a reliable schema migrator.
4. For **Gold/Enterprise**, offer **DB-per-tenant** plus separate namespace and network policies.
5. Implement multi-tenat encryption with **per-tenant KMS keys** with regular key rotation.
6. Configure **SSO per tenant** (OIDC/SAML), **MFA policies**, and tokens with proper **aud**.
