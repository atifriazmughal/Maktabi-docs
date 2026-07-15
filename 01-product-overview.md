# Skolox — Product intro & overview

**Audience:** Business, marketing, or strategic partners  
**Purpose:** High-level product snapshot — not a technical specification  
**Product:** Skolox — multi-tenant SaaS school operations & finance platform  
**Tagline:** One System. Total Control.

---

## 1. What is Skolox?

Skolox is a **multi-tenant SaaS school operations & finance platform** aimed at schools and education operators in **emerging markets** (e.g. Pakistan, broader Asia/Africa). Each school (“tenant”) runs in a **strictly isolated** logical environment with **branch-level** operations where needed.

**Core promise in one line:**  
Help schools **admit students**, **run daily operations**, **bill and collect fees with accounting-grade integrity**, optionally **sell through a school shop/canteen**, and **communicate with parents** — without forcing a full “enterprise accounting product” on small teams.

**Technical foundation (for trust, not deep dive):** PHP / CodeIgniter 4, MySQL, UUID-based identities, DECIMAL money storage, service-oriented architecture, and explicit tenant + RBAC rules so data and permissions stay scoped per school and branch.

---

## 2. Product features (capability map)

Below is a **business-facing** map. Detail depth varies by module maturity.

### Platform (SaaS operator) capabilities

- **Plans & commercial packaging:** subscription plans, feature limits (e.g. max branches, max students, storage), discounts, plan-driven gating.
- **Global RBAC:** permissions registry, roles, platform users; alignment with tenant-side role families (owner, admin, teaching staff, parents, etc.).
- **Module / feature packaging:** clear groupings for what is sold and gated versus how the system thinks internally (domains).

### School (tenant) capabilities

- **School setup:** profile, institute type, timezone, date format, weekends, document numbering prefixes.
- **Branches:** multiple branches within plan limits, branch switcher, multi-school access where applicable.
- **Academic structure:** sessions (lifecycle: ready → active → completed), programs/classes, courses/subjects, batches tied to enrollment.
- **Admissions:** configurable admission depths, dynamic forms, guardian/family linking, siblings, lifecycle tracking, enrollment pipeline with **approval workflows** where policy requires it.
- **Students & guardians:** configurable fields and visibility by surface; guardian linkage; enrollment-aware student hub.
- **Finance & invoicing:** chart of accounts, financial year, currency/precision, taxes, fee/shop products as billable items, **multi-student invoices**, drafts, discounts, payments (including advances and allocation), receipts, adjustments/refunds/void paths.
- **School expenses:** action-based expense entry for non-accountants, optional approval, attachments, same finance engine as income.
- **Shop / canteen:** branch shop models (self-managed, leased, commission), products on invoices, sales in the same money story; inventory depth intentionally light for first sellable scope.
- **Attendance:** daily present/absent usage, settings and automation hooks, monthly reporting direction.
- **Dashboards:** owner-oriented **numbers-first** view (students, collections, dues, trends).
- **Documents & PDFs:** template-driven generation, branding hooks, tenant-scoped storage patterns.
- **Notifications:** channels, templates, scheduling/workers — with **invoice lifecycle → parent messaging** as a primary commercial requirement.
- **Security & governance:** CSRF/CSP direction, structured logging options, transactional boundaries on sensitive financial flows, domain events for extensibility.

---

## 3. Differentiation & unique strengths

1. **Finance-first, not “fees as an afterthought”**  
   Built around a real **chart of accounts**, **double-entry postings**, strict **money precision**, and service-layer orchestration (invoice, finance, payment) rather than only “invoice PDF + Excel”.

2. **True multi-tenant + branch discipline**  
   Tenant isolation and branch scoping are architectural requirements — important for chains, campuses, and future compliance postures.

3. **Configurable admissions & enrollment realism**  
   Multiple admission depths, family/sibling modeling, enrollment lifecycle, and optional **approval** paths — for both small schools and process-heavy institutions.

4. **Shop/canteen as part of the same money story**  
   Shop products participate in the same invoicing/finance fabric as fees.

5. **Operational extensibility without rewriting the core**  
   Domain events, notification infrastructure, document engine, and scoped tenant factories so new modules can attach without breaking finance.

6. **Emerging-market pragmatism**  
   Scope discipline via a defined **Minimum Revenue Product (MRP):** ship admissions + attendance + fees + collections + light parent visibility + notifications **before** exams, deep payroll, full BI, or native mobile — reduces “ERP forever project” risk.

---

## 4. Modules (how the product is grouped)

**Domains (how the system thinks)** — examples: School Core, Identity, Admissions, Attendance, Invoicing, Finance, Shop/Sales.

**Modules (how users navigate / what you sell):**

| Area | Examples |
| ---- | -------- |
| **Platform administration** | Plans, limits, discounts, global permissions & roles |
| **School core** | Settings, branches, sessions, programs, subjects/batches |
| **Admissions & enrollment** | Applications, lifecycle, approvals, enrollment hub |
| **Students** | Configuration, records, profile, links to finance/attendance |
| **Attendance** | Daily marking, policies, monthly views |
| **Finance** | COA, years, taxes, transactions, payer views, expenses |
| **Invoicing & payments** | Invoices, payments, advances, receipts, adjustments |
| **Shop / canteen** | Shops, products, sales, commission-style reporting |
| **Documents & media** | Templates, PDFs, media library |
| **Notifications & scheduling** | Events, templates, delivery workers |
| **Dashboards & reports** | Owner overview, finance summaries, fee/dues/shop reports |
| **Parent access** | Light portal: invoices, downloads, attendance summary |

---

## 5. Maturity narrative (partner-safe)

Skolox is developed under an **MRP-first** discipline: strengthen the revenue-critical school loop before expanding into a “complete education ERP.”

**Mature / strong pillars today**

- Tenant onboarding, branches, and academic skeleton  
- Admissions + enrollment services and approval workflows  
- Invoice, payment, and expense engines on a shared double-entry finance core  
- Document and notification **infrastructure**  
- Dashboard foundations with live operational metrics  
- Platform-side plans, subscriptions, and feature gating for SaaS packaging  

**Actively productizing for a clean go-to-market story**

- Daily attendance UX and attendance dashboard rollups  
- Production-grade invoice print/send (email / WhatsApp) for demos  
- Recurring invoice operational guardrails  
- Thin but real parent portal for invoices and attendance  
- Packaged financial reports and PDF exports  
- End-to-end verification from business events to delivered messages  

**Explicitly post-MRP (roadmap, not launch blockers)**

Full exams/grading, homework, auto-timetables, leave management, deep payroll, stock inventory control, statutory Balance Sheet/P&L as primary product, and native mobile apps. These can ship against customer traction without blocking the first commercial package.

### Language partners can reuse

- “**MRP-focused:** shipping the revenue-critical school loop first.”  
- “**Finance-grade core** with pragmatic UI depth staged by module.”  
- “**Roadmap** includes richer parent experience, report packs, and deeper automation — timed against traction, not a boilerplate feature checklist.”

---

## Document control

- **Owner:** Atif Riaz  
- **Public pack:** part of the Skolox public documentation set  
- **Disclaimer:** This is a product overview for evaluation. Confirm launch targets and commercial commitments directly with the builder before contractual use.
