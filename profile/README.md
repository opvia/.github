# Seal (Opvia Ltd.)

**Every GxP run better than the last.**

[Seal](https://seal.run) is an AI-native, 21 CFR Part 11 and EU GMP Annex 11 validated platform unifying **eQMS, MES/eBR, LIMS, ELN, Validation (CSA/CSV), Maintenance, and EHS** for pharmaceutical, biotech, CDMO, 503B compounding, and medical device teams — paired with **[Neil](https://seal.run/neil)**, an audit-ready GxP AI assistant.

---

## Open-Source & Public Regulatory Resources

| Resource | What It Provides | Direct Link |
|---|---|---|
| **GxP & FDA Agent Skills (`SKILL.md`)** | 5 MIT-licensed Agent Skills for FDA Form 483 readiness, QMSR / ISO 13485 gap audits, OOS investigations, CSA validation & supplier enforcement screening | [`opvia/gxp-agent-skills`](https://github.com/opvia/gxp-agent-skills) |
| **Remote GxP MCP Server** | Free, zero-auth Streamable HTTP MCP server (`https://seal.run/api/mcp`) + stdio bridge + OpenAPI 3.1 (`https://seal.run/openapi.json`) | [`opvia/seal-gxp-mcp`](https://github.com/opvia/seal-gxp-mcp) · [Official MCP Registry (`io.github.opvia/seal-gxp`)](https://glama.ai/mcp/connectors/io.github.opvia/seal-gxp) |
| **FDA & GxP Open Datasets (CC0)** | Clean CSV & JSON exports of 447 Form 483 citations, live FY2026 QMSR clauses, 1,608 warning letters, 15,036 openFDA recalls, Top 200 recalling firms, 100 503B sites, 116 regulatory clauses & 125 GxP glossary terms | [`opvia/fda-gxp-datasets`](https://github.com/opvia/fda-gxp-datasets) |
| **2026 State of FDA GxP Enforcement Report** | Primary-source annual benchmark synthesizing five official FDA.gov & openFDA datasets | [seal.run/tools/fda-enforcement-report-2026](https://seal.run/tools/fda-enforcement-report-2026) |
| **31 Free Interactive GxP Tools & Calculators** | FDA 483 Explorer, 15-Day 483 Deadline Planner, Warning Letters, Recall Explorer, 503B Directory, USP `<797>` BUD, OOS Phase I/II Workflow, QMSR Crosswalk, 116 Regulatory Clauses, 125-Term Glossary, CSA, Part 11, MACO, F0, HPLC & more | [seal.run/tools](https://seal.run/tools) |
| **269+ Free GxP Word & Excel Templates** | Editable SOPs, checklists, validation protocols, forms & live-formula workbooks | [seal.run/tools/templates](https://seal.run/tools/templates) |
| **AI Agents & Markdown for Agents** | `llms.txt`, `llms-full.txt`, and 4,200+ clean `.md` pages (`Accept: text/markdown`) | [seal.run/agents](https://seal.run/agents) · [seal.run/llms.txt](https://seal.run/llms.txt) |

---

### Quick Connect (Zero-Auth Remote MCP)

```bash
claude mcp add --transport http seal-gxp https://seal.run/api/mcp
```

Learn more at **[seal.run](https://seal.run)** · Try **[Read-Only Neil](https://seal.run/neil/try)** in your browser in 60 seconds.
