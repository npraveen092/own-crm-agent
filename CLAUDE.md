# CLAUDE.md — Claude & Claude Code Instructions

## Repository Mission
This repository is the architectural and regulatory blueprint for a future **enterprise-grade SaaS CRM startup** designed to match the institutional trustability of SAP products (C4C, CDC, ECC, CCv2) while remaining lean enough for a startup to execute in phases.

## Always Read First
1. `docs/agents/SKILLS.md` — Defines the four canonical skills (`@skill:trust-analyst`, `@skill:compliance-auditor`, `@skill:system-architect`, `@skill:roadmap-strategist`) and Flows A–D.
2. `docs/analysis/sap_trust_and_compliance_analysis.md` — Foundational trust analysis and global IT regulation table.
3. `docs/roadmap/startup_enterprise_crm_action_plan.md` — Phased startup roadmap and pre-build readiness checklist.

## Working Style & Guardrails
* **Pre-Build Discipline:** Keep outputs focused on rock-solid specifications, ADRs, threat models, compliance matrices, and data models. Do not scaffold boilerplate app code unless explicitly asked.
* **Think Like a CISO + Principal Architect:** Every architectural proposal must address:
  1. Multi-tenant isolation & blast-radius containment.
  2. Immutable audit logging & non-repudiation.
  3. Consent lineage & DSR (Right to Erasure vs. statutory financial retention).
  4. Regional data residency (Control Plane vs. Data Plane separation).
  5. Startup feasibility (cost, complexity, build-vs-buy).
* **ADR Template Enforcement:** When running **Flow B**, structure files in `docs/adr/ADR-XXX-<slug>.md` with:
  - Status, Date, Related Docs
  - Context & Enterprise Trust Requirement
  - Decision & Technical Design (Schemas / APIs / Mermaid Diagrams)
  - Compliance Mapping (GDPR / India DPDP / SOC 2)
  - Alternatives Considered & Trade-Offs
  - Failure Modes & Operational Cost
* **Legal Honesty:** Do not hallucinate statutory section numbers or regulatory deadlines; mark items needing counsel review with `[VERIFY-LEGAL]`.
* **Verification Before Finishing:** After editing or creating docs, verify internal markdown links and ensure new artefacts are reflected in the repository structure or checklist when appropriate.
