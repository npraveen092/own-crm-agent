# Enterprise CRM — Research & Blueprints

This repository houses pre-build research, architectural deep dives, and execution roadmaps for building a high-trust, enterprise-grade SaaS CRM.

Rather than focusing solely on standard CRM features, these documents dissect the foundational trust pillars behind systems like SAP C4C, CDC, ECC, and CCv2—including auditability, multi-tenant isolation, financial/tax localisation, and country-specific IT regulations (GDPR, India's DPDP Act, PIPL, CCPA, and more).

## Repository Structure

```text
.
├── README.md
├── AGENTS.md                                          # OpenAI Codex & universal agentic runner instructions
├── CLAUDE.md                                          # Claude / Claude Code instructions
├── GEMINI.md                                          # Gemini / Gemini CLI instructions
├── .github/
│   └── copilot-instructions.md                        # GitHub Copilot repository instructions
└── docs/
    ├── agents/
    │   └── SKILLS.md                                  # Shared personas, skills & multi-agent workflows
    ├── analysis/
    │   └── sap_trust_and_compliance_analysis.md       # 6 SAP trust pillars + global IT & tax regulations
    └── roadmap/
        └── startup_enterprise_crm_action_plan.md      # Phased startup build & certification roadmap
```

## How to Use This Repository

1. **Read the Foundation:** Start with `docs/analysis/sap_trust_and_compliance_analysis.md` to understand *why* Fortune 500 buyers trust SAP products beyond UI features.
2. **Review the Roadmap:** Use `docs/roadmap/startup_enterprise_crm_action_plan.md` to plan Phase 0 through Phase 4 engineering milestones, compliance gates, and multi-region topology.
3. **Run Agentic Flows:** Open this repository in GitHub Copilot, Claude Code, Gemini CLI, or OpenAI Codex. All four tools reference `docs/agents/SKILLS.md` so you can invoke consistent personas (`@skill:trust-analyst`, `@skill:compliance-auditor`, `@skill:system-architect`, `@skill:roadmap-strategist`) to draft ADRs, country compliance matrices, and RFCs.
