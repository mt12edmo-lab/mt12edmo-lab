# Mike Edmonds

I’m the **Practice Leader for AI & Modernization Services** at [NYSTEC](https://nystec.com), based in the Albany, NY area. I lead a 30+ person consulting practice advising public-sector and healthcare organizations on applied AI, enterprise modernization, cloud architecture (AWS and Azure), data platforms (Snowflake), and enterprise integration (MuleSoft).

This is my personal lab. I build open-source reference tools and practical examples for public-sector, healthcare, and nonprofit teams moving AI from pilot to production. Each project tackles a core operational question: *Can staff trust the answers? Are we ready to release it? What will it cost at scale? Can teams maintain what they build?* All examples use public policy excerpts and synthetic data—no client or employer assets.

## Featured projects

| Operational question | How the tool helps | Project |
| --- | --- | --- |
| **Can staff rely on the answers?** | Tests whether a document assistant respects access permissions, cites sources, declines out-of-scope questions, and blocks prompt injections or unredacted PII/PHI. Runs in GitHub Actions with optional NYS governance checks (`NYS-P24-001`, `LOADinG Act`). | [Secure Policy RAG Assurance](https://github.com/mt12edmo-lab/secure-policy-rag-assurance) · [Sample scorecard](https://github.com/mt12edmo-lab/secure-policy-rag-assurance#sample-executive-scorecard) |
| **Are we ready to let more people use it?** | Evaluates release declarations for human oversight, PII/PHI isolation, model inventory currency, and provider fallback—aligned with NIST AI RMF and NYS policy. Verifies linked evidence files exist and generates a readiness brief for human review. | [Public Sector AI Governance Gate](https://github.com/mt12edmo-lab/public-sector-ai-governance-gate) · [Example blocked declaration](https://github.com/mt12edmo-lab/public-sector-ai-governance-gate/blob/main/examples/ai-system.blocked.yaml) |
| **What will it cost as usage grows?** | Compares inference unit economics across AWS Bedrock, Azure OpenAI, and Google Cloud Vertex AI. Models how tiering, caching, and budget caps affect cost per 1,000 requests—and exports chargeback ledgers and gateway guardrails. | [AI FinOps Unit Economics](https://github.com/mt12edmo-lab/ai-finops-unit-economics) · [Sample report (HTML)](https://github.com/mt12edmo-lab/ai-finops-unit-economics/blob/main/examples/sample_report.html) |
| **Can teams and AI agents safely maintain the codebase?** | Audits repositories set up for Google Antigravity to catch misconfigured agent rules, oversized files, and missing verification commands. Runs in CI on both Governance Gate and RAG Assurance. | [Antigravity Repo Audit](https://github.com/mt12edmo-lab/antigravity-repo-audit) |

## More from the lab

- **Zero-Build Firebase CMS** — A hardened, $0/month static site and Firestore CMS starter for small public-sector or nonprofit teams, built without bundlers or npm dependencies. Includes a browser-based demo editor with no sign-in required. [Repository](https://github.com/mt12edmo-lab/zero-build-firebase-cms) · [Live demo](https://mt12edmo-lab.github.io/zero-build-firebase-cms/)

## Connect

[LinkedIn](https://www.linkedin.com/in/mike-edmonds-64063636/) · [NYSTEC](https://nystec.com)
