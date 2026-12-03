# Seal (Opvia Ltd.)

**Every GxP run better than the last.**

[Seal](https://seal.run) is an AI-native, 21 CFR Part 11 and EU GMP Annex 11 validated platform unifying **eQMS, MES/eBR, LIMS, ELN, Validation (CSA/CSV), Maintenance, and EHS** for pharmaceutical, biotech, CDMO, 503B compounding, and medical device teams, paired with **[Neil](https://seal.run/neil)**, an audit-ready GxP AI assistant.

[![FDA Form 483 Citations](https://seal.run/api/badge?metric=fda-483)](https://seal.run/tools/fda-483-explorer)
[![FDA Orange Book](https://seal.run/api/badge?metric=fda-orange-book)](https://seal.run/tools/fda-orange-book)
[![FDA Purple Book](https://seal.run/api/badge?metric=fda-purple-book)](https://seal.run/tools/fda-purple-book)
[![FDA Class III PMA](https://seal.run/api/badge?metric=fda-pma)](https://seal.run/tools/fda-pma-explorer)
[![Zero-Auth GxP MCP](https://seal.run/api/badge?metric=mcp)](https://seal.run/agents)

---

## Open-Source & Public Regulatory Resources

| Resource | What It Provides | Direct Link |
|---|---|---|
| **Remote GxP & FDA MCP Server (`v1.7.0`)** | Free, zero-auth Streamable HTTP MCP server (`https://seal.run/api/mcp`, 27 tools) + stdio bridge + OpenAPI 3.1 (`https://seal.run/openapi.json`) | [`opvia/seal-gxp-mcp`](https://github.com/opvia/seal-gxp-mcp) \| [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.opvia/seal-gxp) |
| **FDA & GxP Open Datasets (CC0)** | Weekly-refreshed CC0 CSV & JSON exports across 11 official FDA datasets: 48,990 Orange Book drugs, 757 Purple Book BLAs, 57,592 Class III PMAs, 9,389 510(k)s, 7,106 Device Codes, 1,851 Guidances, Form 483s, FY26 QMSR, 1,608 Warning Letters, 15,036 Recalls & Drug Shortages | [`opvia/fda-gxp-datasets`](https://github.com/opvia/fda-gxp-datasets) |
| **13 GxP & FDA Agent Skills (`SKILL.md`)** | MIT-licensed Agent Skills for Orange Book, Purple Book, PMAs, 510(k)s, Device Codes, Guidance, Drug Shortages, Form 483s, QMSR, EU MDR, Annex 22 AI, OOS & CSA | [`opvia/gxp-agent-skills`](https://github.com/opvia/gxp-agent-skills) |
| **47 Free Interactive GxP Tools & Calculators** | FDA Orange Book, Purple Book, Class III PMA, 510(k), Device Classification, Form 483 Explorer, Warning Letters, Recalls, Drug Shortages, 503B Directory, QMSR Crosswalk, EU MDR, Annex 11/22 AI, 3-Year ROI, Validation Cost & Software Selector | [seal.run/tools](https://seal.run/tools) |
| **Live FDA Chart Cards & RSS Data Feed** | Embeddable `1200×627` Swiss PNG charts (`/api/chart-card?id=...`) plus public JSON and RSS 2.0 feed for LinkedIn and editorial syndication | [JSON Feed](https://seal.run/api/social-drops) \| [RSS 2.0](https://seal.run/api/social-drops?format=rss) |
| **2026 State of FDA GxP Enforcement Report** | Primary-source annual benchmark synthesizing five official FDA.gov & openFDA datasets | [seal.run/tools/fda-enforcement-report-2026](https://seal.run/tools/fda-enforcement-report-2026) |
| **AI Agents & Markdown for Agents** | `llms.txt`, `llms-full.txt`, and 5,097 clean `.md` pages (`Accept: text/markdown`) | [seal.run/agents](https://seal.run/agents) \| [seal.run/llms.txt](https://seal.run/llms.txt) |

---

### Live FY2026 FDA QMSR Benchmark

[![Top ISO 13485 clauses FDA cited since QMSR went live](https://seal.run/api/chart-card?id=qmsr-fy26)](https://seal.run/tools/fda-483-explorer)

### Quick Connect (Zero-Auth Remote MCP)

```bash
claude mcp add --transport http seal-gxp https://seal.run/api/mcp
```

Learn more at **[seal.run](https://seal.run)** \| View **[Pricing](https://seal.run/pricing)** \| Try **[Read-Only Neil](https://seal.run/neil/try)** in your browser in 60 seconds.
