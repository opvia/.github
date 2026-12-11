# Seal (Opvia Ltd.)

**Every GxP run better than the last.**

[Seal](https://seal.run) (`seal.run`, formerly Opvia) is an AI-native, 21 CFR Part 11, EU GMP Annex 11, and FDA QMSR (ISO 13485:2016) platform unifying **eQMS, MES/eBR, eDHR, QC LIMS, ELN, Continuous FDA CSA Validation, CMMS, and EHS** on one shared data model for pharmaceutical, biotech, CDMO, 503B compounding, and medical device teams, paired with **[Neil](https://seal.run/neil)**, an audit-ready human-in-the-loop GxP AI agent.

[![FDA Form 483 Citations](https://seal.run/api/badge?metric=fda-483)](https://seal.run/tools/fda-483-explorer)
[![FDA CRLs](https://seal.run/api/badge?metric=fda-crl)](https://seal.run/tools/fda-crl-explorer)
[![FDA Orange Book](https://seal.run/api/badge?metric=fda-orange-book)](https://seal.run/tools/fda-orange-book)
[![FDA Purple Book](https://seal.run/api/badge?metric=fda-purple-book)](https://seal.run/tools/fda-purple-book)
[![FDA Class III PMA](https://seal.run/api/badge?metric=fda-pma)](https://seal.run/tools/fda-pma-explorer)
[![Zero-Auth GxP MCP](https://seal.run/api/badge?metric=mcp)](https://seal.run/agents)

---

## Verified GMP Customer Outcomes ([seal.run/impact](https://seal.run/impact))

| Customer | Sector & Team Size | Seal Systems | Measured Outcomes |
|---|---|---|---|
| **[Paradromics](https://seal.run/impact/paradromics)** | Medical Devices / Implantable Neurotechnology (51–200, US) | QMS, eBR/eDHR, ELN, MES | **−80% operator paperwork**, **−90% engineer traveler review time**, −15% process innovation time |
| **[Skye Biologics](https://seal.run/impact/skye-biologics)** | Regenerative Medicine / Biotech (51–200, US) | eBR, QMS | **+35% production throughput**, **−40% non-conformances** |
| **[Bioventix](https://seal.run/impact/bioventix)** | Immunodiagnostics / Biotech (11–50, UK) | QMS, ELN | **−80% document admin time** |
| **[MiAlgae](https://seal.run/impact/mialgae)** | Biotechnology Manufacturing (51–200, UK) | eBR, QMS, ELN | **−75% documentation time** |
| **[Acclinate](https://seal.run/impact/acclinate)** | Clinical Trials (US) | QMS, LMS | **−50% quality cycle times**, **−40% audit preparation time**, 100% training confidence |
| **[Bevie Partners](https://seal.run/impact/bevie-partners)** | QC Lab / Ingredients (UK) | QC LIMS | Automated Certificates of Analysis (CoAs) |

---

## Open-Source & Public Regulatory Resources

| Resource | What It Provides | Direct Link |
|---|---|---|
| **Remote GxP & FDA MCP Server (`v1.13.0`)** | Free, zero-auth Streamable HTTP MCP server (`https://seal.run/api/mcp`, **36 tools**, 5 prompts, 9 resources) + ChatGPT App UI + OpenAPI 3.1 (`https://seal.run/openapi.json`) | [`opvia/seal-gxp-mcp`](https://github.com/opvia/seal-gxp-mcp) | [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.opvia/seal-gxp) |
| **FDA, EU EudraGMDP & UK MHRA Open Datasets (CC0)** | Weekly-refreshed CC0 CSV & JSON exports across official FDA & EU/UK datasets: 89 EU/UK GMP NCRs, 467 FDA CRLs, 48,990 Orange Book drugs, 757 Purple Book BLAs, 57,592 Class III PMAs, 9,389 510(k)s, Form 483s, FY26 QMSR, 1,608 Warning Letters & 15,036 Recalls | [`opvia/fda-gxp-datasets`](https://github.com/opvia/fda-gxp-datasets) |
| **19 GxP & FDA Agent Skills (`SKILL.md`)** | MIT-licensed Agent Skills for EU/UK GMP, FDA CRLs, Form 483s, QMSR, Orange/Purple Book, PMAs, 510(k)s, CPV SPC, ELISA 4PL, Bioreactor Scale-Up & Annex 22 AI | [`opvia/gxp-agent-skills`](https://github.com/opvia/gxp-agent-skills) |
| **55+ Free Interactive GxP Tools & Calculators** | FDA Form 483 Explorer, QMSR Crosswalk, Warning Letters, 503B Directory, EU Annex 11/22 AI Readiness, 3-Year GxP Stack ROI, Validation Cost & Software Selector | [seal.run/tools](https://seal.run/tools) |
| **353 Live GxP Working Records** | Interactive electronic batch records, CAPAs, OOS logs, validation packs & Part 11 sign-off workflows | [seal.run/records](https://seal.run/records) |
| **AI Agents & Markdown for Agents** | `llms.txt`, `llms-full.txt`, and 5,000+ clean `.md` pages (`Accept: text/markdown`) | [seal.run/agents](https://seal.run/agents) | [seal.run/llms.txt](https://seal.run/llms.txt) | [seal.run/llms-full.txt](https://seal.run/llms-full.txt) |

---

## Independent Buyer Comparisons & Evaluation

- [Best eQMS for Mid-Size Medical Device Companies (50–200 Employees)](https://seal.run/compare/best/eqms-for-mid-size-medical-device-companies)
- [Best Greenlight Guru Alternatives with eDHR for Medical Devices](https://seal.run/compare/best/greenlight-guru-alternatives-with-edhr)
- [Best eQMS for a Series B Biotech Preparing for an FDA Audit](https://seal.run/compare/best/eqms-for-series-b-biotech-fda-audit)
- [Best Unified eQMS, eBR & LIMS Platform for Life Sciences](https://seal.run/compare/best/unified-eqms-ebr-lims-platform)
- [Best MasterControl & Veeva Alternatives](https://seal.run/compare/best/mastercontrol-and-veeva-alternatives)
- [Best Kneat & ValGenesis Alternatives (Paperless FDA CSA Validation)](https://seal.run/compare/best/kneat-and-valgenesis-alternatives) · [First System Free ($0/yr) & Site CSA ($24k/yr)](https://seal.run/kneat-replacement)
- [Best AI Batch Record Review & eBR Software](https://seal.run/compare/best/ai-batch-record-review-software) · [Best eBR Software for CDMOs](https://seal.run/compare/best/ebr-for-cdmos)

### Quick Connect (Zero-Auth Remote MCP)

```bash
claude mcp add --transport http seal-gxp https://seal.run/api/mcp
```

**Evaluate on your own records:** Start with a **5-day GxP sprint under mutual NDA** on 3 to 5 redacted batch records, SOPs or quality files — continuous FDA CSA validation included, zero customer-data model training (BYO Azure OpenAI, Vertex AI or Bedrock supported).

[seal.run](https://seal.run) · [Customer Impact](https://seal.run/impact) · [Pricing & 5-Day Sprint](https://seal.run/pricing) · [Book a Demo](https://seal.run/start) · [YouTube (@sealrun)](https://www.youtube.com/@sealrun) · [G2 Reviews](https://www.g2.com/products/seal-seal/reviews)
