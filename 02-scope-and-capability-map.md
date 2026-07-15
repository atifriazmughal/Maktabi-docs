# Skolox — Scope & capability map

**Audience:** Clients, partners, product evaluators  
**Purpose:** Explain what Skolox aims to sell first (MRP), how the product is structured, and what is intentionally deferred.

---

## 1. MRP goal (Minimum Revenue Product)

Enable a school to:

1. Admit students  
2. Track attendance  
3. Generate fees & invoices  
4. Manage light school shop / canteen sales  
5. Collect payments  
6. Notify parents  
7. View simple dashboards & supporting reports  

**Golden rule:** if a feature does not help **admissions, attendance, fees, payments, or shop sales**, it is **not MRP**.

---

## 2. Domains vs modules

| Concept | Meaning |
| ------- | ------- |
| **Domain** | Business responsibility boundary — how the system thinks (Finance, Invoicing, Admissions, …) |
| **Module** | Feature packaging / UI grouping — how users navigate and what plans can gate |

Code and business rules are organized by **domain**. Menus, routes, and commercial packaging are organized by **module**.

```mermaid
flowchart TB
  subgraph domains [Domains_system_thinks]
    SchoolCore
    Identity
    Admissions
    Attendance
    Invoicing
    Finance
    ShopSales
  end
  subgraph modules [Modules_users_see]
    Dashboard
    AdmissionsUI[Admissions]
    StudentsUI[Students]
    FeesUI[Invoices_Payments]
    ShopUI[Shop]
    ReportsUI[Reports]
  end
  domains --> modules
```

### Domain map (locked product thinking)

| Domain | Responsibilities |
| ------ | ---------------- |
| **School Core** | Profile, branches, sessions, programs/courses, settings |
| **Identity** | Students, parents/guardians, staff, roles, permissions |
| **Admissions** | Applications, family linking, enrollment lifecycle, approvals |
| **Attendance** | Daily marking, monthly reports |
| **Invoicing** | Invoice aggregate, items, discounts, status & payment-state logic |
| **Finance** | Chart of accounts, taxes, ledger, policies, payments, expenses |
| **Shop / Sales** | Branch stores, products, commission models, shop sales |

![Domain map](assets/skolox-domain-map.png)

---

## 3. Two products in one platform

### A) Platform (SaaS operator)

- Pricing plans, offers (monthly/annual), feature limits and quotas  
- Global permissions & roles  
- Membership checkout → order → payment proof → subscription activation  
- Management tools for schools, billing contact, renewals  

### B) School (tenant ERP)

Subdomain-isolated school operations: academic setup, admissions, students, attendance, invoicing, finance, shop, documents, notifications, dashboards.

**Primary school loop:**

```text
admit → enroll → bill → collect → account → notify
```

---

## 4. MRP capability map (what you sell first)

| Area | Purpose | Typical capability |
| ---- | ------- | ------------------ |
| **Core school setup** | Onboarding foundation | Profile, branches, sessions, programs |
| **Owner dashboard** | Instant visibility | Students, attendance summary, collections, dues, shop totals (numbers-first) |
| **Smart admissions** | Replace paper/Excel | Dynamic forms, family/siblings, lifecycle, approvals, enrollment |
| **Student & parent records** | Single source of truth | Configurable fields, guardian links |
| **Attendance** | Daily operational dependency | Class-wise present/absent, same-day edit, monthly report (no biometrics in MRP) |
| **Manual timetable (basic)** | Completeness perception | Manual periods, class-based view/print — no auto clash engine |
| **Fees, invoicing & collections** | Core revenue | COA, products/fees, multi-student invoices, payments, advances, receipts, adjustments, expenses |
| **Shop / canteen** | Extra selling edge | Self-managed / leased / commission shops; products on invoices; light reporting; **no deep stock in MRP** |
| **Parent access (light)** | Trust | Login, view/download invoices, attendance view |
| **Notifications** | Reduce follow-ups | Fee/shop-related WhatsApp, email, in-app — on a full extensible notification backbone |
| **Basic financial reports** | Sales support | Collections, dues, student ledger, shop sales, printable PDF direction |

---

## 5. Explicitly out of MRP (roadmap)

Not required to start selling the defined package:

- Full exams & grading  
- Homework & tests  
- Automated timetables  
- Leave management  
- Deep payroll & salaries as a primary product  
- Inventory stock control  
- Full statutory accounting packs (Balance Sheet / P&L as the main pitch)  
- Native mobile app  

These remain valid **roadmap** items timed against customer traction.

---

## 6. How to talk about readiness

Prefer framing over percentages:

| Pillars | Direction |
| ------- | --------- |
| **Strong today** | School core, admissions/enrollment services, finance/invoice/payment engines, document & notification infrastructure, plan gating / SaaS membership spine |
| **Active productization** | Daily attendance UX, invoice send/print polish, recurring operational guardrails, parent portal thin slice, report packs, end-to-end notification demos |
| **Deferred by design** | Items in §5 |

This keeps partner conversations honest without confusing internal build tracking with contractual commitments.
