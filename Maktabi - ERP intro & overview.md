# Maktabi — School ERP: Intro & Overview

**Audience:** Business, marketing, or strategic partners  
**Purpose:** High-level product snapshot — not a technical specification  
**Product:** Maktabi — multi-tenant SaaS school management & finance platform

---

## 1. What is Maktabi?

Maktabi is a **multi-tenant SaaS school ERP** aimed at schools and education operators in **emerging markets** (e.g. Pakistan, broader Asia/Africa). Each school (“tenant”) runs in a **strictly isolated** logical environment with **branch-level** operations where needed.

**Core promise in one line:**  
Help schools **admit students**, **run daily operations**, **bill and collect fees with accounting-grade integrity**, optionally **sell through a school shop/canteen**, and **communicate with parents** — without forcing a full “enterprise accounting product” on small teams.

**Technical foundation (for trust, not deep dive):** PHP / CodeIgniter 4, MySQL, UUID-based identities, DECIMAL money storage, service-oriented architecture, and explicit tenant + RBAC rules so data and permissions stay scoped per school and branch.

---

## 2. Product features (capability map)

Below is a **business-facing** map. Detail depth varies by module maturity.

### Platform (SaaS operator) capabilities

- **Plans & commercial packaging:** subscription plans, feature limits (e.g. max branches, max students, storage), discounts, plan-driven gating concepts.
- **Global RBAC:** permissions registry, roles, platform users; alignment with tenant-side role families (owner, admin, teaching staff, parents, etc.).
- **Module / sub-module registry:** way to think about “application vs product vs customer-facing” feature groupings (ongoing linkage to pricing is part of the roadmap).

### School (tenant) capabilities

- **School setup:** profile, institute type, timezone, date format, weekends, document numbering prefixes.
- **Branches:** multiple branches within plan limits, branch switcher, multi-school access where applicable.
- **Academic structure:** sessions (lifecycle: ready → active → completed), programs/classes (including degree-style vs class-grade paths), courses/subjects, batch/group concepts tied to enrollment.
- **Admissions:** configurable admission flows (e.g. fast vs family-oriented vs assessment-oriented), dynamic forms, guardian/family linking, siblings, lifecycle tracking, documents for pre-admission profiles, enrollment pipeline with **approval workflows** where policies require it.
- **Students & guardians:** configurable student fields and visibility by surface (forms, reports, screens); guardian linkage; enrollment-aware student hub patterns (listing/profile polish is an active focus area).
- **Finance & invoicing:** chart of accounts, financial year, currency/precision, taxes, fee/shop products as billable items, **multi-student invoices**, drafts, discounts, status vs payment state, payments (including advances and allocation), receipts, adjustments/refunds/void paths (productization and edge-case hardening continue).
- **School expenses:** action-based expense entry for non-accountants, optional approval, attachments, integration with the same finance engine used for income.
- **Shop / canteen:** branch shop models (self-managed, leased, commission), products usable on invoices, sales tied into finance; inventory depth is intentionally light for the first sellable scope.
- **Attendance:** present/absent style daily usage, settings and automation hooks, monthly reporting direction — with **production daily UI** and dashboard rollups still on the critical path for “complete daily operations” positioning.
- **Dashboards:** owner-oriented **numbers-first** dashboard direction (students, collections, dues, trends) with tab/card architecture; some cards and drill-downs still being completed.
- **Documents & PDFs:** template-driven document generation (replacing legacy PDF approaches over time), branding hooks, storage patterns suitable for tenant-scoped assets.
- **Notifications:** engine for channels, templates, scheduling/workers — with **invoice lifecycle → parent messaging** as the primary MRP sales requirement (full end-to-end wiring and template set still in flight).
- **Security & governance:** CSP/CSRF direction, structured logging options, transactional boundaries on sensitive financial flows, domain events pattern for extensibility.

---

## 3. Differentiation & unique strengths

1. **Finance-first, not “fees as an afterthought”**
  Built around a real **chart of accounts**, **double-entry postings** for money movements, strict **money precision** rules, and service-layer orchestration (`InvoiceService`, `FinanceService`, `PaymentService`, etc.) rather than only “invoice PDF + Excel”.
2. **True multi-tenant + branch discipline**
  Tenant isolation and branch scoping are architectural requirements (not optional filters), which matters for chains, campuses, and future compliance postures.
3. **Configurable admissions & enrollment realism**
  Multiple admission “depths”, family/sibling modeling, enrollment lifecycle services, and optional **approval** paths — aimed at both small schools and more process-heavy institutions.
4. **Shop/canteen as part of the same money story**
  Shop products can participate in the same invoicing/finance fabric as fees — useful where schools monetize daily purchases and want one operational view.
5. **Operational extensibility without UI chaos**
  Domain events, notification infrastructure, document engine, and scoped “tenant context” factories are designed so new modules (reports, portals, integrations) can attach without rewriting the financial core.
6. **Emerging-market pragmatism**
  Scope discipline via a defined **Minimum Revenue Product (MRP)**: ship admissions + attendance + fees + collections + light parent visibility + notifications, **before** exams, payroll, full BI, or mobile-native apps — reduces “ERP forever project” risk.

---

## 4. Modules (how the product is grouped)

**Domains (how the system thinks)** — examples: School Core, Identity, Admissions, Attendance, Invoicing, Finance, Shop/Sales.

**Modules (how users navigate / what you sell)** — typical groupings:


| Area                           | Examples                                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------------------- |
| **Platform administration**    | Plans, limits, discounts, global permissions & roles, module registry                             |
| **School core**                | Settings, branches, sessions, programs, subjects/batches                                          |
| **Admissions & enrollment**    | Applications, lifecycle, approvals, enrollment hub                                                |
| **Students**                   | Configuration, records, profile, links to finance/attendance                                      |
| **Attendance**                 | Daily marking, policies, monthly views                                                            |
| **Finance**                    | COA, years, taxes, transactions, payer views, expenses                                            |
| **Invoicing & payments**       | Invoices, payments, advances, receipts, adjustments                                               |
| **Shop / canteen**             | Shops, products, sales, commission-style reporting (evolving)                                     |
| **Documents & media**          | Templates, PDFs, media library                                                                    |
| **Notifications & scheduling** | Events, templates, delivery workers                                                               |
| **Dashboards & reports**       | Owner overview, finance summaries, standard fee/dues/shop reports (reports layer still expanding) |
| **Parent access (target)**     | Light portal: invoices, downloads, attendance summary                                             |


---

## 5. Overall status & remaining work

### Where the product is today (high level)

Internal MRP execution notes describe the platform as approximately **~76–80%** ready against the **defined MRP sellable scope**, with **finance/invoicing/payments** among the strongest pillars, and **UX/productization** work remaining on attendance surfaces, invoice print/send, parent portal, and packaged reports.

**Strong / advanced relative to many “school admin” tools**

- Core tenant onboarding, branches, academic skeleton  
- Admissions + enrollment services + approvals direction  
- Invoice and payment engine, expenses path, payer/finance screens (evolving)  
- Notification and document **infrastructure**  
- Dashboard **foundation** with real data for several owner metrics

**Still in motion for a clean MRP launch narrative**

- **Attendance:** backend/settings direction exists; **daily production UI** + dashboard attendance rollups remain priority  
- **Timetable (minimal):** small manual timetable often still expected for “completeness” perception  
- **Invoice delivery:** production-grade **PDF templates** + **send** flows (email/WhatsApp) fully wired for sales demos  
- **Recurring invoices:** scheduler + operational guardrails  
- **Parent portal:** thin but real login experience for invoices/attendance  
- **Standard financial reports + PDF exports** (fee collection, dues, student ledger, shop sales)  
- **Notifications:** end-to-end verified flows from business events to delivered messages  
- **Student UX:** polished list/profile as the obvious “single pane” for admins

### Explicitly post-MRP (not required to start selling the defined package)

Examples called out in internal scope: full exams/grading, homework modules, auto-timetables, leave management, deep payroll, stock/inventory control, full statutory accounting packs (Balance Sheet/P&L as primary product), native mobile app. These can be **roadmap** items without blocking the first commercial story.

### Suggested partner-safe language

- “**MRP-focused:** shipping the revenue-critical school loop first.”  
- “**Finance-grade core** with pragmatic UI depth staged by module.”  
- “**Roadmap** includes richer parent experience, report packs, and deeper automation — timed against customer traction, not boilerplate feature lists.”

---

## Document control

- **Owner:** Atif Riaz - 13th-May-2026.  
- **Supporting detail in repo:** `README.md`, `MRP.md`, `MRP_TRACKING.md`, `MODULES.md`, `erp-domains.md`, `documentation/Maktabi2-CompleteWorkSummary.md` (technical/history-oriented).  
- **Disclaimer:** percentages and dates are **internal estimates** from documentation snapshots; always confirm the latest launch target and module status with the build team before contractual or press use.

