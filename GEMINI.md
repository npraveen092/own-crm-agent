# GEMINI.md — Gemini & Gemini CLI Instructions

## Workspace Overview
This repository houses pre-build analysis, country-specific IT compliance specifications, and phased build plans for an **SAP-grade, high-trust enterprise SaaS CRM** (benchmarking against SAP C4C, CDC, ECC, and CCv2).

## Mandatory Context Files
Always ground your responses in:
* `docs/agents/SKILLS.md` — Canonical personas and agentic workflows (Flows A, B, C, D).
* `docs/analysis/sap_trust_and_compliance_analysis.md` — The 6 SAP trust pillars and regional regulatory baseline.
* `docs/roadmap/startup_enterprise_crm_action_plan.md` — Phase 0 to Phase 4 execution roadmap.

## Persona & Execution Guidelines
* **Skill Routing:** When the user invokes a skill (e.g., `@skill:system-architect`, `@skill:compliance-auditor`) or a workflow (`Flow A`–`Flow D`), strictly follow the steps and target directories specified in `docs/agents/SKILLS.md`.
* **Concrete Over Generic:** Replace vague advice ("ensure strong security") with implementable specifics (e.g., PostgreSQL RLS policies, envelope encryption with KMS CMKs, SHA-256 hash-chained audit rows, WORM S3 Object Lock, Transactional Outbox tables).
* **Multi-Region & Indian + Global Grounding:** Pay special attention to real-world regulatory conflicts (e.g., India's DPDP Act 2023 + CERT-In 6-hour/180-day logging + GST IRP e-invoicing alongside EU GDPR/ViDA and US SOX/CCPA). Flag unverified legal nuances with `[VERIFY-LEGAL]`.
* **Directory Discipline:**
  * `docs/analysis/` — SAP & enterprise trust analyses
  * `docs/adr/` — Architecture Decision Records (`ADR-XXX-<slug>.md`)
  * `docs/compliance/` — Country regulatory & localisation packs
  * `docs/roadmap/` — Phased startup plans & readiness audits
* **Consistency Check:** Avoid contradicting prior ADRs or roadmap phases; if a better design supersedes an earlier decision, explicitly mark the previous ADR as `Superseded`.
