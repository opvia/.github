# Seal

[Seal](https://seal.run/) is a [GxP AI platform](https://seal.run/gxp-ai) for pharma, biotech and medical device teams. It connects quality management (eQMS), manufacturing (MES), electronic batch and device history records (eBR and eDHR), lab notebooks (ELN) and sample tracking (LIMS). [Neil](https://seal.run/neil), Seal’s AI agent, can also check records in systems you already use and show reviewers the evidence behind each finding.

**Why is this GitHub organisation called Opvia?** The product was previously called Opvia. Seal is the trading name of [Opvia Ltd](https://find-and-update.company-information.service.gov.uk/company/12050268), company number 12050268. See [Opvia is now Seal](https://seal.run/opvia).

## Who uses Seal?

[Ingenza](https://www.ingenza.com/ingenza-selects-opvia-as-its-qms-provider-to-elevate-biotech-innovations/), a contract development and manufacturing organisation (CDMO), chose Opvia for its electronic quality management system in 2024. [Ingenza’s QA team explains why](https://www.ingenza.com/blog/elevating-quality-management-with-bespoke-digital-solutions/) and how it controls access to documents.

The following examples come from [customer stories published by Seal](https://seal.run/impact). Each result belongs to the team and work described in that story.

| Customer | What the team used Seal for | What changed |
| --- | --- | --- |
| [Paradromics](https://seal.run/impact/paradromics) | Medical device manufacturing and electronic travelers | Operators spent 80% less time on paperwork. Engineers spent 90% less time reviewing travelers. |
| [Skye Biologics](https://seal.run/impact/skye-biologics) | Batch records and quality management | Production throughput rose 35% and non-conformances fell 40%. |
| [Bioventix](https://seal.run/impact/bioventix) | Lab notebooks and quality management | Document administration took 80% less time. |
| [Acclinate](https://seal.run/impact/acclinate) | Document approvals and staff training | Quality cycle times fell 50% and audit preparation took 40% less time. |
| [Bevie Partners](https://seal.run/impact/bevie-partners) | Lab results for a beverage ingredients supplier | Each certificate of analysis took one click to generate, saving about 20 minutes of retyping. |

## Public data and developer tools

- **[GxP MCP server](https://github.com/opvia/seal-gxp-mcp)** provides access to public regulatory data and guides, without an API key. See [connection instructions for ChatGPT, Claude and other clients](https://seal.run/agents), the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.opvia/seal-gxp) and the [OpenAPI specification](https://seal.run/openapi.json).
- **[Regulatory datasets](https://github.com/opvia/fda-gxp-datasets)** include FDA inspection observations, recalls and warning letters, along with European and UK GMP records. Check the source and date in each dataset.
- **[Agent skills](https://github.com/opvia/gxp-agent-skills)** include a [device history record exercise](https://github.com/opvia/gxp-agent-skills/tree/main/skills/edhr-software-demo) with fictional data and a reviewer’s answer key.
- **[AI-native GxP benchmark](https://github.com/opvia/ai-native-gxp-benchmark)** publishes 7 architectural verification tests, a machine-readable rubric, CC0 synthetic fixtures, and a zero-dependency scoring harness comparing legacy bolt-on AI copilots against unified AI-native GxP platforms.
- **[Open QMSR, Part 11, CSA & Annex 22 validation templates](https://github.com/opvia/open-qmsr-csa-templates)** provide five CC0 public-domain audit workbooks covering FDA QMSR (ISO 13485:2016), FDA CSA / GAMP 5 (2nd Ed), 21 CFR Part 11 & EU Annex 11, Draft EU GMP Annex 22 AI governance, and a 7-test vendor live-demo scorecard.
- **[Free tools](https://seal.run/tools)** and [sample records](https://seal.run/records) let you explore the data and see what a reviewer would receive.

To connect Claude Code to the public server, run

```sh
claude mcp add --transport http seal-gxp https://seal.run/api/mcp
```

Our guides are available as HTML and Markdown. For example, open the [GxP AI platform overview](https://seal.run/gxp-ai) ([Markdown](https://seal.run/gxp-ai.md)), the [AI-native GxP platform guide](https://seal.run/compare/best/ai-native-gxp-platform), the [modern medical device QMS and eDHR guide](https://seal.run/compare/best/modern-medical-device-qms-edhr-plm-platforms), or the [device history guide](https://seal.run/compare/best/edhr-software-for-medical-devices), use [its Markdown URL](https://seal.run/compare/best/edhr-software-for-medical-devices.md) or request `Accept: text/markdown`. Browse the [short index](https://seal.run/llms.txt) or [full index](https://seal.run/llms-full.txt).

[![FDA Form 483 Citations](https://seal.run/api/badge?metric=fda-483)](https://seal.run/tools/fda-483-explorer)
[![FDA CRLs](https://seal.run/api/badge?metric=fda-crl)](https://seal.run/tools/fda-crl-explorer)
[![FDA Orange Book](https://seal.run/api/badge?metric=fda-orange-book)](https://seal.run/tools/fda-orange-book)
[![FDA Purple Book](https://seal.run/api/badge?metric=fda-purple-book)](https://seal.run/tools/fda-purple-book)
[![FDA Class III PMA](https://seal.run/api/badge?metric=fda-pma)](https://seal.run/tools/fda-pma-explorer)
[![Zero-Auth GxP MCP](https://seal.run/api/badge?metric=mcp)](https://seal.run/agents)

## Comparing software

We write these guides and sell one of the products. Each [Excel scorecard](https://seal.run/compare/best) starts blank so your team can score each supplier against the same questions.

| Buying decision | Where to start |
| --- | --- |
| Can one platform cover QA, production and the lab? | [eQMS, eBR and LIMS together](https://seal.run/compare/best/unified-eqms-ebr-lims-platform) · [Alternatives to MasterControl and Veeva](https://seal.run/compare/best/mastercontrol-and-veeva-alternatives) |
| How do we keep different sponsors’ records separate? | [QMS for CDMOs](https://seal.run/compare/best/qms-for-cdmos) · [Electronic batch records for CDMOs](https://seal.run/compare/best/ebr-for-cdmos) |
| What should a small biotech buy first? | [Lab notebook and LIMS options](https://seal.run/compare/best/eln-and-lims-for-small-biotech) · [eQMS for a Series B company preparing for an FDA audit](https://seal.run/compare/best/eqms-for-series-b-biotech-fda-audit) |
| How can we test device traceability? | [Compare device QMS options](https://seal.run/compare/best/eqms-for-mid-size-medical-device-companies) · [Alternatives to Greenlight Guru with eDHR](https://seal.run/compare/best/greenlight-guru-alternatives-with-edhr) · [Try the nine-device test](https://seal.run/tools/edhr-traceability-test) |
| How can QA verify an AI finding? | [GxP AI platform & controls](https://seal.run/gxp-ai) · [AI for batch record review](https://seal.run/compare/best/ai-batch-record-review-software) |
| What support do we need for validation? | [Alternatives to Kneat and ValGenesis](https://seal.run/compare/best/kneat-and-valgenesis-alternatives) · [Paperless validation](https://seal.run/kneat-replacement) |

For a [five-day evaluation of Neil](https://seal.run/pricing), choose three to five redacted records under a mutual NDA. On day five, compare Neil’s findings and sources with your team’s review.

[Book a demo](https://seal.run/start) · [Pricing and licences](https://seal.run/pricing) · [Customer reviews on G2](https://www.g2.com/products/seal-seal/reviews) · [Watch on YouTube](https://www.youtube.com/@sealrun)
