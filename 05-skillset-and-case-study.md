# Skolox — Skillset & case study

**Audience:** Employers and technical hiring managers  
**Role framing:** Solo / lead builder of a multi-tenant SaaS school operations & finance platform (Skolox)

---

## 1. One-paragraph summary

I design and build **Skolox**, a multi-tenant SaaS platform that helps schools **admit students, run daily operations, bill and collect fees with accounting-grade integrity, optionally sell through a shop/canteen, and notify parents**. The work spans product scoping (MRP discipline), multi-tenant architecture, double-entry finance, domain events, document generation, RBAC, and a platform billing loop for subscriptions and plan entitlements.

---

## 2. Skills ↔ evidence in this pack

| Skill | Where to look |
| ----- | ------------- |
| Product thinking / MRP scoping | [02-scope-and-capability-map.md](02-scope-and-capability-map.md) |
| Multi-tenant SaaS design | [03-architecture-and-approaches.md](03-architecture-and-approaches.md) §2 |
| PHP 8 / CodeIgniter service architecture | [03](03-architecture-and-approaches.md) §1, §6 |
| UUID identity & data integrity | [03](03-architecture-and-approaches.md) §3 |
| Money precision & double-entry finance | [03](03-architecture-and-approaches.md) §4 · [04](04-technical-deep-dives.md) case 2 |
| Domain events & transactional consistency | [03](03-architecture-and-approaches.md) §5 |
| Plan packaging / feature gates / quotas | [04](04-technical-deep-dives.md) case 1 |
| SaaS membership / orders / subscriptions | [04](04-technical-deep-dives.md) case 3 · [assets/skolox-saas-billing-flow.png](assets/skolox-saas-billing-flow.png) |
| Documents / template-driven PDFs | [03](03-architecture-and-approaches.md) §9 |
| RBAC & branch-aware permissions | [03](03-architecture-and-approaches.md) §9–10 |
| Emerging-market pragmatism | [01-product-overview.md](01-product-overview.md) §3, §5 |

---

## 3. Case study (problem → approach → outcome)

### Problem

Schools in emerging markets need more than a student spreadsheet and an invoice PDF. They need **tenant-isolated** operations, **trustworthy fee collection**, optional canteen revenue in the **same finance story**, and a path to **parent visibility** — without waiting years for a “full ERP” that never ships.

### Approach

- Define a **Minimum Revenue Product** around admissions → attendance → bill → collect → notify  
- Enforce **non-negotiable foundation rules**: tenant isolation, DECIMAL money, UUID identity, RBAC, timezone integrity  
- Separate **platform SaaS billing** (plans, cart, proof, subscription snapshot) from **tenant ERP services**  
- Center billing on **invoice aggregates + double-entry postings + transactional domain events**  
- Gate commercial limits through a **feature gate** reading frozen entitlements  
- Prefer **infrastructure that extends** (notifications, documents, events) over one-off scripts  

### Outcome

A coherent platform narrative and architecture where:

- Finance is a first-class product pillar, not an afterthought  
- New modules can attach without rewriting the money core  
- Client conversations can distinguish **sellable now** vs **roadmap** without vanity checklists  
- Employer reviewers can inspect approaches that match senior multi-tenant SaaS expectations  

---

## 4. Technical keywords (for recruiters)

PHP 8.3 · CodeIgniter 4 · MySQL 8 · multi-tenancy · UUID v6 · RBAC · DECIMAL money · double-entry accounting · invoicing · payment allocation · domain events · transactional outbox-style dispatch · SaaS subscriptions · plan feature gates · document/PDF pipelines · service-oriented architecture · emerging-market SaaS

---

## 5. Contact & links

- **Public documentation:** [github.com/atifriazmughal/Skolox-docs](https://github.com/atifriazmughal/Skolox-docs/)  
- **Author:** Atif Riaz  

Source code for Skolox is developed in a **private** repository. This public pack is the intentional showcase for scope, approaches, and skillset.
