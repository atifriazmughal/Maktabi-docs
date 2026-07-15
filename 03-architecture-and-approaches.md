# Skolox — Architecture & approaches

**Audience:** Technical evaluators, hiring managers, senior engineers  
**Purpose:** Explain how Skolox is built — patterns and constraints, not a deploy guide.

---

## 1. Stack

| Layer | Choice |
| ----- | ------ |
| Runtime | PHP 8.3 |
| Framework | CodeIgniter 4 |
| Database | MySQL 8 |
| Identity | UUID v6 — `BINARY(16)` in DB, string in application layer |
| Auth / RBAC | Permissions → roles → users (no direct user permissions) |
| Documents | Template-driven PDF pipeline (Browsershot primary) |
| Architecture style | Thin controllers · domain services · transactional events |

---

## 2. Multi-tenancy

Every tenant (“**Idara**” / school) is logically isolated.

- Tenant tables carry `idara_id`  
- Branch-aware tables also carry `branch_id`  
- School HTTP uses **subdomain → session → school base controller** with ready-made tenant/branch filters  
- Runtime identity and settings flow through a **TenantContext** with scoped factories (finance, invoice, enrollment, documents, approvals, …)  
- Listeners, jobs, and management paths without a school session use **explicit tenant construction** — not a session-first shortcut  

**Design rule:** tenant isolation is a foundation requirement, not an optional `WHERE` clause bolted on later.

```mermaid
sequenceDiagram
  participant Browser
  participant SchoolHTTP as School_subdomain
  participant TC as TenantContext
  participant Services as Domain_services
  participant DB as MySQL
  Browser->>SchoolHTTP: Request
  SchoolHTTP->>TC: Resolve idara + branch + settings
  SchoolHTTP->>Services: Orchestrate via scoped factories
  Services->>DB: Queries always scoped by tenant (and branch)
```

---

## 3. Identity standard (UUID)

- Generate UUID v6 via a shared UUID service  
- Store as `BINARY(16)`  
- Use string UUIDs in PHP, APIs, and views  
- Hydrate binary columns at read boundaries before HTML/JSON (never pass raw binary to templates)  
- Prefer UUIDs over auto-increment IDs for entity identity across the product  

---

## 4. Money & finance integrity

| Rule | Practice |
| ---- | -------- |
| Storage | `DECIMAL(10,3)` — never float for money |
| Calculation | Normalize inputs; keep three-decimal precision internally |
| Display | Shared format helpers for UI; do not escape HTML currency markup |
| Ledger | **FinanceService** as pure double-entry engine (build, validate, persist, reverse) |
| Invoices | **InvoiceService** owns workflow, items, discounts, posting instructions |
| Collections | **PaymentService** orchestrates money-in (invoice pay, advances, other income) with receipt discipline |
| Policy | Accounting policy + tenant default accounts drive account selection for common flows |

Financial mutations that must stay consistent with side effects (documents, notifications, membership) are wrapped in a **shared DB + event transaction boundary**.

---

## 5. Domain events

- Business events emit through a single helper (`trigger_event`) with keys registered in a central registry  
- Listeners are wired by event key (not ad-hoc framework hooks in domain code)  
- Critical flows buffer events until the outer DB transaction commits — listeners never see rolled-back state  

This keeps finance and enrollment cores free of hard-wired UI/notification side effects while remaining extensible.

---

## 6. Service boundaries

| Layer | Responsibility |
| ----- | -------------- |
| Controllers | Permission checks, request orchestration, HTML/JSON hybrid responses |
| `Services` (tenant ERP) | School subdomain business workflows |
| `GlobalServices` (apex) | Account & management SaaS: cart, orders, subscriptions, platform billing |
| Documents / templates | Render & dispatch; not a dumping ground for catalog/editor orchestration |
| Views | Presentation only — no business rules |

**Controllers stay thin.** New capability is added as focused services with clear roles.

---

## 7. SaaS membership (platform) spine

Commercial entitlement is anchored on the **school (`idara`)**, not a transient cart row.

Design principles:

1. Limits come from a **frozen plan snapshot** at subscription activation (not live catalog drift)  
2. Checkout selects **monthly or annual** offers  
3. Billing contact may differ from the school owner  
4. Apex cart is session-shaped for the membership MVP  

```mermaid
sequenceDiagram
  participant Member
  participant Cart as Session_cart
  participant Order as Order_service
  participant Pay as Payment_proof
  participant Mgmt as Management_approval
  participant Sub as Subscription
  Member->>Cart: Add school + plan offer
  Member->>Order: Checkout
  Order-->>Member: Pending payment
  Member->>Pay: Submit proof
  Mgmt->>Pay: Approve
  Pay->>Sub: Activate from paid order
```

See also: [assets/skolox-saas-billing-flow.png](assets/skolox-saas-billing-flow.png) and the deep dive in [04-technical-deep-dives.md](04-technical-deep-dives.md).

---

## 8. Plan feature gating

Purchased plan options are enforced through a dedicated **feature gate** service:

- Boolean modules (e.g. scholarships, recurring invoices, portals, channels)  
- Numeric quotas (students, staff portal users, roles, per-branch monthly invoice/payment caps, shop types, …)  
- Controllers check quotas **before** inserts; downgrades do not purge existing rows  

Entitlements for an active school are read from the **subscription snapshot** path, so billing and ERP stay aligned.

---

## 9. Documents & security posture (high level)

- New PDFs use a **document service** + per-document template/component registries (legacy one-off PDF helpers are deprecated for new work)  
- Tenant branding and template overrides are first-class  
- Generated files are delivered through secure document routes  
- RBAC: `hasSchoolPermission`-style checks at method entry; branch access validated where roles are branch-scoped  
- CSRF protection and defensive HTML escaping are baseline expectations in school UI  

---

## 10. Engineering constraints (non-negotiable)

A change that breaks any of the following is rejected:

1. Tenant isolation  
2. Financial integrity (precision + double-entry discipline)  
3. Permission hierarchy  
4. Timezone integrity (UTC storage, tenant TZ display)  
5. UUID identity standard  

These rules are treated as product DNA — not optional style preferences.

---

## Related reading in this pack

- Product story: [01-product-overview.md](01-product-overview.md)  
- Scope: [02-scope-and-capability-map.md](02-scope-and-capability-map.md)  
- Case studies: [04-technical-deep-dives.md](04-technical-deep-dives.md)  
- Skills: [05-skillset-and-case-study.md](05-skillset-and-case-study.md)
