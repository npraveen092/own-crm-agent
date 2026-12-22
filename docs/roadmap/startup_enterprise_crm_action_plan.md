# Startup Action Plan: Building an SAP-Grade, High-Trust Enterprise CRM

> **Purpose:** Translate the architectural and regulatory lessons from SAP (C4C, CDC, ECC, CCv2) into a pragmatic, phased engineering and compliance roadmap executable by a lean startup team—without trying to recreate SAP's full surface area on Day 1.

---

## Strategic Positioning: How a Startup Beats Incumbents on Trust

A startup cannot out-spend SAP on 100+ legacy modules, nor should it try. Instead, build a **Modern Trust-First CRM Core** with:
1. **Audit-grade data integrity by default** (borrowed from ECC/C4C).
2. **Privacy, consent, and identity governance built in** (borrowed from CDC).
3. **Cloud-native isolation, clean APIs, and zero-downtime extensibility** (borrowed from CCv2 & BTP).
4. **Targeted initial wedge:** Pick one high-compliance vertical or regional corridor first (e.g., India + EU B2B enterprises, or Manufacturing/Logistics B2B CRM) before expanding global localisation packs.

---

## Phased Execution Roadmap

### Phase 0: Pre-Build Architecture & Design Specifications (Months 0–2)
*Focus: Lock down irreversible architectural invariants before writing production application code.*

* **Deliverables:**
  * **ADR-001 — Multi-Tenancy & Isolation Strategy:** Define hybrid isolation model (shared compute + strict Row-Level Security / schema-per-tenant for mid-market; dedicated DB & optional dedicated cluster/VPC for Enterprise tier).
  * **ADR-002 — Immutable Audit Log & Change Document Engine:** Design append-only event/change-document store capturing actor, tenant, entity, field-level before/after diffs, request correlation ID, and cryptographic hash chaining for tamper-evidence.
  * **ADR-003 — Consent & Identity Ledger (CDC-Lite):** Model purpose-tagged PII fields, policy versioning, jurisdiction tags, and DSR orchestration (export + anonymisation without breaking foreign keys or financial aggregates).
  * **ADR-004 — Data Residency & Region Routing Architecture:** Design a Global Control Plane (tenant routing metadata only, zero customer PII) separated from Regional Data Planes (`ap-south-1` Mumbai, `eu-central-1` Frankfurt, `us-east-1` Virginia).
  * **ADR-005 — Clean-Core Extensibility & Integration Contract:** Define event bus (Transactional Outbox + Kafka/NATS), webhook signing, idempotency keys, and sandboxed custom fields/workflows so customer extensions never break upgrades.

---

### Phase 1: Trust Kernel & Minimal Viable Enterprise Core (Months 3–6)
*Focus: Ship the non-negotiable trust foundation alongside a focused B2B CRM core (Accounts, Contacts, Leads, Opportunities, Quotes).*

* **Engineering Milestones:**
  1. **Identity & Access Control:**
     * Native SSO (SAML 2.0 / OIDC), SCIM 2.0 user provisioning, MFA enforcement.
     * Hierarchical RBAC + Attribute-Based Access Control (ABAC) for territory, business unit, and field-level masking.
     * Configurable Segregation of Duties (SoD) approval rules (e.g., discount > 15% requires Finance/VP sign-off).
  2. **Audit & Observability Backbone:**
     * Automatic middleware/database-level capture of every mutation into the immutable audit store.
     * Customer-facing Audit Log Explorer + SIEM export (Splunk, Datadog, Microsoft Sentinel via syslog/webhooks).
     * 180-day+ tamper-evident security log retention aligned with India CERT-In and enterprise InfoSec baselines.
  3. **Core CRM + Deterministic State Machines:**
     * Strict lifecycle transitions for Lead -> Opportunity -> Quote -> Order handoff.
     * Built-in sandbox environment support (Dev/Sandbox -> Production config promotion).
  4. **Security & SDLC Hygiene:**
     * Automated SAST/DAST, dependency scanning, SBOM generation, secret scanning, and least-privilege IAM via Infrastructure-as-Code (Terraform/OpenTofu).

---

### Phase 2: Privacy Governance, Compliance Automation & First Regional Wedge (Months 7–10)
*Focus: Pass your first Fortune 500 / regulated enterprise security & legal procurement review.*

* **Compliance & Privacy Milestones:**
  1. **Consent & Privacy Engine:**
     * Customer-facing Consent & Preference APIs (versioned policy notices, double opt-in, withdrawal propagation).
     * Automated DSR workflow (Right to Access JSON/CSV bundle + Right to Erasure / PII pseudonymisation engine that preserves statutory tax/order aggregates).
  2. **First Regional Compliance Packs (Recommended Wedge: India + EU):**
     * **India Pack:** DPDP Act consent notice templates & withdrawal tracking, CERT-In incident logging readiness, GSTIN validation & HSN/SAC hooks for Quote-to-Order handoff, `ap-south-1` Mumbai data residency pinning.
     * **EU Pack:** GDPR DPA generator, sub-processor registry, 72-hour breach response runbook, `eu-central-1` Frankfurt data residency pinning, VAT ID validation.
  3. **SOC 2 Type I Readiness:**
     * Implement continuous compliance monitoring (e.g., Vanta / Drata / open-source policy-as-code checks).
     * Formalise Incident Response Plan, Business Continuity / DR Plan (tested quarterly), and Vulnerability Management Policy.
     * Publish a public **Trust Center** displaying architecture diagrams, encryption standards, uptime history, and DPA downloads.

---

### Phase 3: Enterprise Certifications, Financial Controls & Multi-Region Scale (Months 11–18)
*Focus: Move upmarket into publicly listed, financial, and multinational accounts.*

* **Key Milestones:**
  1. **Independent Attestations:**
     * Complete **SOC 2 Type II** (6–12 month observation window) and **ISO/IEC 27001** certification.
     * Scope **SOC 1 Type II** if your CRM quotes, pricing rules, or billing integrations directly impact customer revenue recognition (SOX compliance).
  2. **Cryptographic & Network Sovereignty:**
     * Launch **BYOK / CMK** (Customer-Managed Keys via AWS KMS / Azure Key Vault / GCP KMS).
     * Launch Private Connectivity (AWS PrivateLink / Azure Private Link) and IP allowlisting per tenant.
  3. **ERP & Ecosystem Integration Grade:**
     * Production-grade bi-directional connectors (SAP S/4HANA / ECC via OData/RFC/CPI, NetSuite, Tally/Zoho Books for Indian mid-market) with Dead-Letter Queues, retry policies, and reconciliation dashboards.
  4. **Multi-Region Residency Expansion:**
     * Add US (`us-east-1` / CCPA-CPRA opt-out + GPC controls) and Middle East (`me-central-1` / UAE & KSA PDPL readiness) data planes using the Phase 0 Control/Data plane split.

---

### Phase 4: Deep Localisation Packs & Vertical Specialisation (Month 18+)
*Focus: Expand global footprint safely via modular compliance plugins.*

* **Country Tax & E-Invoicing Adapters:** Integrate certified local compliance partners/APIs (e.g., India IRP/GSPs, EU Peppol/FatturaPA/XRechnung, Brazil SEFAZ NF-e, Saudi ZATCA) rather than maintaining raw government protocol bindings in-house during early scale.
* **Sectoral Compliance Add-ons:** HIPAA BAA tier (US Healthcare), DORA operational resilience packages (EU Financial Services), and optional isolated China deployment architecture if entering Mainland China.

---

## Recommended Startup Tech & Governance Stack (Reference Blueprint)

| Layer | Recommended Approach | Why It Aligns with SAP-Grade Trust |
| :--- | :--- | :--- |
| **Control Plane vs. Data Plane** | Region-independent control plane; strictly pinned regional data planes | Prevents accidental cross-border PII leakage under GDPR, DPDP, and PDPL |
| **Primary Persistence** | PostgreSQL with Row-Level Security (RLS) + optional schema/DB isolation per Enterprise tenant | ACID transactions, mature audit tooling, predictable backup/PITR |
| **Audit & Consent Ledger** | Append-only partitioned tables + WORM object storage archival (S3 Object Lock / Immutable Blob) | Tamper-evident audit trails and low-cost 7–10 year statutory retention |
| **Async & ERP Sync** | Transactional Outbox Pattern + Kafka / Redpanda / NATS JetStream | Zero lost commercial events; deterministic replay on downstream ERP outages |
| **Policy & Authorisation** | Open Policy Agent (OPA) / Cedar + structured RBAC/ABAC | Decoupled, testable access and data-residency policies |
| **Infrastructure & Security** | Terraform/OpenTofu, KMS envelope encryption, Zero-Trust mTLS service mesh | Reproducible multi-region environments and clean auditor evidence |

---

## Pre-Build Readiness Checklist

Before moving from this research repository into active codebase development, ensure the following artefacts exist in `docs/`:
- [ ] Completed `sap_trust_and_compliance_analysis.md` (Done)
- [ ] Completed `startup_enterprise_crm_action_plan.md` (Done)
- [ ] ADR-001: Multi-Tenant Isolation & Data Residency Topology
- [ ] ADR-002: Immutable Change Document & Audit Log Schema
- [ ] ADR-003: Consent Ledger & Automated DSR Erasure vs. Retention Specification
- [ ] Country Compliance Matrix for initial target launch markets (e.g., India + EU)
- [ ] Threat Model & Security Questionnaire (SIG Lite / CAIQ) baseline answers
