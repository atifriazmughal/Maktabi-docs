# Skolox — Technical deep dives

**Audience:** Employers and technical reviewers  
**Purpose:** Three short case studies that show how architectural principles show up in real product decisions. Not API dumps or schema exports.

---

## Case study 1 — Plan feature gating & quotas

### Problem

SaaS schools buy plans with different **modules** (on/off) and **limits** (max students, roles, monthly invoice volume, shop types). If every screen reads raw plan strings differently, gating becomes inconsistent — and downgrades become dangerous.

### Approach

A dedicated **Feature Gate** service is the single enforcement point:

- Reads entitlements from **TenantContext** (backed by the school’s **frozen subscription snapshot**, not live catalog drift)  
- Exposes clear boolean helpers (`scholarshipsEnabled`, portal flags, channel flags, …)  
- Exposes numeric limits and **`checkCan*`** helpers used **before** creating roles, students, draft invoices, payments, expenses, shops, etc.  
- Supports **tenant-wide** and **per-branch** quotas (including month-to-date caps in the school’s timezone)  
- **Downgrade rule:** new inserts are blocked when at capacity; existing rows remain usable (no retroactive purge)

```mermaid
flowchart LR
  Snapshot[Subscription_plan_snapshot]
  TC[TenantContext]
  FG[FeatureGateService]
  Ctrl[School_controllers]
  Snapshot --> TC --> FG
  Ctrl -->|checkCan_before_insert| FG
```

### Outcome

Commercial packaging (what was sold) and runtime behavior (what the school may do) stay aligned. Controllers stay honest at the edge; domain services stay reusable without baking plan math into every workflow.

---

## Case study 2 — Invoice aggregate & financial integrity

### Problem

School billing is not “one PDF.” An invoice has a header, line items, discounts, payment state, and ledger impact. Ad-hoc loads across controllers and print paths create drift: documents disagree with UI, partial payments disagree with accounting.

### Approach

1. **Single approved read path** for invoice header + indexed items + indexed discounts (aggregate loader), used by UI, documents, and listeners.  
2. **Writes** stay in invoice / payment / finance services — the loader is read-only.  
3. Money uses **DECIMAL(10,3)** with shared normalize/display helpers — never float.  
4. **FinanceService** posts double-entry ledgers; **PaymentService** orchestrates money-in and allocation; receipt numbering is centralized.  
5. Critical flows wrap DB work and **domain events** in one transactional boundary so notifications/documents cannot fire on rolled-back state.

```mermaid
flowchart TB
  UI[School_UI_or_document]
  Agg[Invoice_aggregate_loader]
  Inv[InvoiceService]
  Pay[PaymentService]
  Fin[FinanceService_double_entry]
  UI --> Agg
  Inv --> Fin
  Pay --> Fin
  Inv -.->|after_commit_events| Notify[Notifications_documents]
  Pay -.->|after_commit_events| Notify
```

### Outcome

Finance becomes a trustworthy product pillar: the same numbers drive screens, prints, and ledgers. New channels (WhatsApp send, parent portal views) attach without inventing a second invoice truth.

---

## Case study 3 — SaaS membership billing loop

### Problem

Skolox itself is a SaaS product: members create schools, pick plans, pay (often via manual proof in emerging markets), and unlock entitlements. Mixing platform billing with tenant ERP services creates messy ownership and wrong entitlement sources.

### Approach

- Keep platform orchestration in **GlobalServices** (apex `/account` and `/management`)  
- Keep school ERP in tenant **Services** + **TenantContext**  
- Entitlement anchor = **school id**, with limits from **subscription snapshot JSON** frozen at activation  
- Checkout: session cart → order → payment proof → **management approval** → subscription activate → optional order PDF  
- Free-tier school create can place a zero / auto-activated path without training staff on a fake payment  

![SaaS membership & billing flow](assets/skolox-saas-billing-flow.png)

```mermaid
sequenceDiagram
  participant Member
  participant Cart
  participant Order
  participant Proof as Payment_proof
  participant Mgmt as Management
  participant Sub as Subscription
  participant ERP as School_ERP_gates
  Member->>Cart: Select offer
  Member->>Order: Checkout pending_payment
  Member->>Proof: Upload proof
  Mgmt->>Proof: Approve
  Proof->>Sub: Activate snapshot entitlements
  ERP->>Sub: Read limits via FeatureGate
```

### Outcome

Operators get a clear membership story; schools get consistent plan limits inside ERP. Billing events feed the same notification infrastructure used elsewhere, without coupling ledger finance of a school to platform AR.

---

## How these three connect

| Concern | Mechanism |
| ------- | --------- |
| What was sold | Plan offers + subscription snapshot |
| What is allowed | Feature gate quotas & flags |
| What money does | Invoice + payment + double-entry finance |
| What people hear | Domain events after commit |

Together they show a finance-first SaaS ERP designed for emerging-market operations — not a form CRUD app with a PDF stitched on top.
