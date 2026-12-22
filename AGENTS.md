# AGENTS.md — OpenAI Codex & Universal Agent Instructions

## Project Context
This repository contains pre-build architectural research, regulatory compliance blueprints, and phased execution roadmaps for building an **SAP-grade, high-trust enterprise SaaS CRM** (inspired by the trust foundations of SAP C4C, CDC, ECC, and CCv2).

**Current Phase:** Research, Architecture & Specification (no production application code unless explicitly requested).

## Source of Truth
Before generating or modifying any file, inspect:
1. `docs/agents/SKILLS.md` — Shared personas (`@skill:*`) and standard workflows (Flow A–D).
2. `docs/analysis/sap_trust_and_compliance_analysis.md` — Core SAP trust pillars and global regulatory baseline.
3. `docs/roadmap/startup_enterprise_crm_action_plan.md` — Phased startup execution plan.

## Operating Instructions for Codex / Universal Agents
* **Adopt the Right Skill:** Match every task to one or more skills in `docs/agents/SKILLS.md` (`@skill:trust-analyst`, `@skill:compliance-auditor`, `@skill:system-architect`, `@skill:roadmap-strategist`).
* **Follow Output Conventions:**
  * Analysis docs -> `docs/analysis/<slug>.md`
  * Architecture Decision Records -> `docs/adr/ADR-XXX-<slug>.md`
  * Country compliance packs -> `docs/compliance/<country-code>-compliance-pack.md`
  * Roadmaps & audits -> `docs/roadmap/<slug>.md`
* **Engineering Rigour:** Include concrete SQL/JSON schemas, Mermaid architecture or sequence diagrams, threat considerations, and failure-mode mitigations whenever designing technical subsystems.
* **Regulatory Integrity:** Never invent statutory clause numbers, government portal URLs, or certification rules. Tag uncertain or fast-changing legal specifics with `[VERIFY-LEGAL]`.
* **Keep Docs Synchronised:** When adding a new ADR or compliance pack, update `README.md` or `docs/roadmap/startup_enterprise_crm_action_plan.md` if it closes a checklist item.
