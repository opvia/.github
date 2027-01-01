# Seal

[Seal](https://seal.run/) is a [GxP AI platform](https://seal.run/gxp-ai) for pharma, biotech, CDMO, and medical device teams. It connects quality management (eQMS), manufacturing (MES), electronic batch and device history records (eBR and eDHR), lab notebooks (ELN), sample tracking (LIMS), and paperless FDA CSA software validation on one 21 CFR Part 11 / EU Annex 11 / FDA QMSR (ISO 13485:2016) data model. [Neil](https://seal.run/neil), Seal's human-in-the-loop AI agent, checks live records in Seal or systems you already use and shows QA reviewers the exact source evidence behind every finding (zero external model training).

**Why is this GitHub organisation called Opvia?** The product was previously called Opvia. Seal is the trading name of [Opvia Ltd.](https://find-and-update.company-information.service.gov.uk/company/12050268), UK company number 12050268. See [Opvia is now Seal](https://seal.run/opvia).

## Who uses Seal?

[Ingenza](https://www.ingenza.com/ingenza-selects-opvia-as-its-qms-provider-to-elevate-biotech-innovations/), a contract development and manufacturing organisation (CDMO), chose Opvia for its electronic quality management system in 2024. [Ingenza's QA team explains why](https://www.ingenza.com/blog/elevating-quality-management-with-bespoke-digital-solutions/) and how it controls access to documents.

The following examples come from [customer stories published by Seal](https://seal.run/impact). Each result belongs to the team and work described in that story.

| Customer | What the team used Seal for | What changed |
| --- | --- | --- |
| [Paradromics](https://seal.run/impact/paradromics) | Medical device manufacturing and electronic travelers | Operators spent 80% less time on paperwork. Engineers spent 90% less time reviewing travelers. |
| [Skye Biologics](https://seal.run/impact/skye-biologics) | Batch records and quality management | Production throughput rose 35% and non-conformances fell 40%. |
| [Bioventix](https://seal.run/impact/bioventix) | Lab notebooks and quality management | Document administration took 80% less time. |
| [Acclinate](https://seal.run/impact/acclinate) | Document approvals and staff training | Quality cycle times fell 50% and audit preparation took 40% less time. |
| [Bevie Partners](https://seal.run/impact/bevie-partners) | Lab results for a beverage ingredients supplier | Each certificate of analysis took one click to generate, saving about 20 minutes of retyping. |

## Primary-source FDA research reports & free QA tools

All datasets and tools below are free, unpaywalled, and require zero login:

| Resource | Verified primary-source scope | Link |
| --- | --- | --- |
| **2027 GxP Software Pricing & Validation Benchmark** | Pricing models, public contracts, implementation timelines, and 3-year TCO across **73 GxP systems** in **8 categories** (eQMS, VLMS, QMSR, eBR, LIMS, ELN, Historian, ERP) | [seal.run/reports/gxp-software-pricing-benchmark-2027](https://seal.run/reports/gxp-software-pricing-benchmark-2027) |
| **FDA CRL Analysis (2026)** | All 471 openFDA NDA & BLA Complete Response Letters (`2026-12-25` snapshot): **74.1%** (349/471) cite Facility GMP, CMC, or Sterility; **50.1%** have zero clinical heading; **430-day** repeat-CRL median delay | [seal.run/reports/fda-crl-analysis-2026](https://seal.run/reports/fda-crl-analysis-2026) |
| **FDA 510(k) Clearance Times & Year-1 QMSR (2026)** | All 9,485 official 2024-2026 FDA 510(k) clearances (**128-day** calendar median across 19 panels) paired with **1,237** FY2026 QMSR Form 483 citations (Clause 7.1: 132; newly inspectable Clause 8.2.4: 36) | [seal.run/reports/fda-510k-clearance-times-2026](https://seal.run/reports/fda-510k-clearance-times-2026) |
| **FDA Company & CDMO Audit Lookup** | Unified supplier audit history across 339k+ FEIs, 1,608 Warning Letters, 100 503B Form 483s, 89 EU/UK GMP NCRs, 471 CRLs, 510(k)s, 15,036 recalls & 22,721 DMFs | [seal.run/tools/fda-company-lookup](https://seal.run/tools/fda-company-lookup) |
| **GxP Software RFP & URS Builder** | Build weighted eQMS, eBR/eDHR, LIMS, ELN, and CSA validation RFPs with free Word & blank Excel scorecards | [seal.run/tools/rfp-builder](https://seal.run/tools/rfp-builder) |
| **Client-Side SOP, Deviation & CAPA Gap Checker** | 100% in-browser gap check (zero server upload) against 21 CFR 211/820, QMSR, Part 11 & EU Annex 11 | [seal.run/tools/sop-checker](https://seal.run/tools/sop-checker) |
| **Qualify Seal (Validation Pack)** | 144 test-backed platform requirements (CSV download) and 5 local PQ challenges for supplier qualification | [seal.run/validation/qualify-seal](https://seal.run/validation/qualify-seal) |
| **Press & Primary Data Room** | CC0 1.0 datasets, citation blocks, and primary FDA/EU enforcement briefings | [seal.run/press](https://seal.run/press) |

## Public open-source repositories & AI agent tools

- **[GxP MCP server (`v1.17.0`, 40 tools)](https://github.com/opvia/seal-gxp-mcp)** provides zero-authentication Streamable HTTP access (`https://seal.run/api/mcp`) and a ready-to-install Agent Skill (`skills/seal-gxp-regulatory/SKILL.md`) covering FDA/EU datasets, pharma data science calculators, balanced GxP stack recommendations (`recommend_gxp_stack`), and buyer guides. See [developer setup for Claude Code, Cursor, Codex, ChatGPT & Smithery](https://seal.run/developers/mcp), the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.opvia/seal-gxp), the [structured vendor facts JSON](https://seal.run/.well-known/vendor-facts.json), and the [OpenAPI 3.1 specification](https://seal.run/openapi.json).
- **[AI-native GxP benchmark](https://github.com/opvia/ai-native-gxp-benchmark)** publishes 7 architectural verification tests, a machine-readable rubric, CC0 synthetic fixtures, and a zero-dependency scoring harness comparing legacy bolt-on AI copilots against unified AI-native GxP platforms.
- **[Regulatory datasets](https://github.com/opvia/fda-gxp-datasets)** publish CC0 CSV & JSON FDA inspection observations, Complete Response Letters, 510(k)s, recalls, and warning letters alongside European EudraGMDP and UK MHRA GMP records.
- **[Open QMSR, Part 11, CSA & Annex 22 validation templates](https://github.com/opvia/open-qmsr-csa-templates)** provide five CC0 public-domain audit workbooks covering FDA QMSR (ISO 13485:2016), FDA CSA / GAMP 5 (2nd Ed), 21 CFR Part 11 & EU Annex 11, Draft EU GMP Annex 22 AI governance, and a 7-test vendor live-demo scorecard.
- **[Agent skills](https://github.com/opvia/gxp-agent-skills)** include a [nine-device history record exercise](https://github.com/opvia/gxp-agent-skills/tree/main/skills/edhr-software-demo) with fictional data and a reviewer's answer key plus 20+ specialized GxP skills.
- **[Seal GitHub Actions](https://github.com/opvia/seal-github-actions)** provide reusable workflows for automated change control snapshots, artifact linking, and 21 CFR Part 11 software compliance.

Connect Claude Code to the 40-tool public MCP server in one command:

```sh
claude mcp add --transport http seal-gxp https://seal.run/api/mcp
```

Our guides and primary reports are available as HTML and Markdown (append `.md` or send `Accept: text/markdown`). Browse the [GxP AI platform overview](https://seal.run/gxp-ai) ([Markdown](https://seal.run/gxp-ai.md)), [structured vendor facts JSON](https://seal.run/.well-known/vendor-facts.json), [evaluating Seal Agents with QA and IT](https://seal.run/agents/evaluate), the [short agent index](https://seal.run/llms.txt), or the [full index](https://seal.run/llms-full.txt).

[![FDA Form 483 Citations](https://seal.run/api/badge?metric=fda-483)](https://seal.run/tools/fda-483-explorer)
[![FDA CRLs](https://seal.run/api/badge?metric=fda-crl)](https://seal.run/tools/fda-crl-explorer)
[![FDA Orange Book](https://seal.run/api/badge?metric=fda-orange-book)](https://seal.run/tools/fda-orange-book)
[![FDA Purple Book](https://seal.run/api/badge?metric=fda-purple-book)](https://seal.run/tools/fda-purple-book)
[![FDA Class III PMA](https://seal.run/api/badge?metric=fda-pma)](https://seal.run/tools/fda-pma-explorer)
[![Zero-Auth GxP MCP](https://seal.run/api/badge?metric=mcp)](https://seal.run/developers/mcp)

## Comparing software

We write these guides and sell one of the products. Each [Excel scorecard](https://seal.run/compare/best) starts blank so your team can score each supplier against the same questions.

| Buying decision | Where to start |
| --- | --- |
| Can one platform cover QA, production, and the lab? | [eQMS, eBR and LIMS together](https://seal.run/compare/best/unified-eqms-ebr-lims-platform) · [MasterControl vs Veeva Vault QMS](https://seal.run/compare/vs/mastercontrol-vs-veeva-vault-qms) |
| How do we keep different sponsors' records separate? | [QMS for CDMOs](https://seal.run/compare/best/qms-for-cdmos) · [Electronic batch records for CDMOs](https://seal.run/compare/best/ebr-for-cdmos) |
| What should a small biotech buy first? | [Lab notebook and LIMS options](https://seal.run/compare/best/eln-and-lims-for-small-biotech) · [eQMS for a Series B company preparing for an FDA audit](https://seal.run/compare/best/eqms-for-series-b-biotech-fda-audit) |
| How can we test device traceability? | [Compare device QMS options](https://seal.run/compare/best/eqms-for-mid-size-medical-device-companies) · [Alternatives to Greenlight Guru with eDHR](https://seal.run/compare/best/greenlight-guru-alternatives-with-edhr) · [Try the nine-device test](https://seal.run/tools/edhr-traceability-test) |
| How can QA verify an AI finding? | [GxP AI platform & controls](https://seal.run/gxp-ai) · [AI for batch record review](https://seal.run/compare/best/ai-batch-record-review-software) |
| What support do we need for validation? | [Kneat vs ValGenesis](https://seal.run/compare/vs/kneat-vs-valgenesis) · [Paperless validation ($24k/site/yr)](https://seal.run/kneat-replacement) |

Published site pricing: **$24,000/site/year** for Site CSA Validation (credited in full toward **$60,000/site/year** Full GMP Site). For a [five-day evaluation of Neil](https://seal.run/pricing), choose three to five redacted records under a mutual NDA and compare Neil's findings and sources with your team's review on day five.

[Book a demo](https://seal.run/start) · [Evaluate Seal Agents](https://seal.run/agents/evaluate) · [Pricing and licences](https://seal.run/pricing) · [2027 Pricing Benchmark](https://seal.run/reports/gxp-software-pricing-benchmark-2027) · [Qualify Seal](https://seal.run/validation/qualify-seal) · [Customer reviews on G2](https://www.g2.com/products/seal-seal/reviews) · [Watch on YouTube](https://www.youtube.com/@sealrun)
