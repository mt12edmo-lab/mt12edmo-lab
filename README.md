<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Mike Edmonds — Practice Leader, AI &amp; Modernization Services at NYSTEC" src="./assets/banner-light.svg" width="100%">
</picture>

<p align="left">
  <a href="https://www.linkedin.com/in/mike-edmonds-64063636/"><img src="https://img.shields.io/badge/LinkedIn-Mike%20Edmonds-0F172A?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://nystec.com"><img src="https://img.shields.io/badge/NYSTEC-AI%20%26%20Modernization-0F766E?style=flat-square" alt="NYSTEC"></a>
  <img src="https://img.shields.io/badge/Data-Public%20%26%20Synthetic%20Only-334155?style=flat-square" alt="Public and synthetic data only">
</p>

I lead a 30+ person consulting practice at [NYSTEC](https://nystec.com) advising public-sector and healthcare organizations on applied AI, enterprise modernization, cloud architecture (AWS and Azure), data platforms (Snowflake), and enterprise integration (MuleSoft).

This is my personal lab—open-source reference tools and practical examples for public-sector, healthcare, and nonprofit teams moving AI from pilot to production. All examples use public policy excerpts and synthetic data, with zero client or employer assets.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/lifecycle-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/lifecycle-light.svg">
  <img alt="AI Pilot-to-Production Lifecycle: 01 Trust, 02 Readiness, 03 Economics, 04 Maintainability" src="./assets/lifecycle-light.svg" width="100%">
</picture>

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong>01 · Can staff rely on the answers?</strong></p>
      <p>
        <a href="https://github.com/mt12edmo-lab/secure-policy-rag-assurance"><strong>Secure Policy RAG Assurance</strong></a><br>
        Tests whether a document assistant respects access permissions, cites sources, declines out-of-scope questions, and blocks prompt injections or unredacted PII/PHI. Runs in GitHub Actions with optional NYS governance checks (<code>NYS-P24-001</code>, <code>LOADinG Act</code>).
      </p>
      <p>
        <img src="https://img.shields.io/badge/Python-CLI%20%26%20Action-1E293B?style=flat-square" alt="Python CLI and GitHub Action">
        <img src="https://img.shields.io/badge/OWASP%20%7C%20ATLAS-Security%20Gate-0F766E?style=flat-square" alt="OWASP and MITRE ATLAS">
      </p>
      <p>
        <a href="https://github.com/mt12edmo-lab/secure-policy-rag-assurance">Repository</a> ·
        <a href="https://github.com/mt12edmo-lab/secure-policy-rag-assurance#sample-executive-scorecard">Sample scorecard</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <p><strong>02 · Are we ready to let more people use it?</strong></p>
      <p>
        <a href="https://github.com/mt12edmo-lab/public-sector-ai-governance-gate"><strong>Public Sector AI Governance Gate</strong></a><br>
        Evaluates release declarations for human oversight, PII/PHI isolation, model inventory currency, and provider fallback—aligned with NIST AI RMF and NYS policy. Verifies linked evidence files exist and generates a readiness brief for human review.
      </p>
      <p>
        <img src="https://img.shields.io/badge/GitHub%20Action-Policy%20as%20Code-1E293B?style=flat-square" alt="GitHub Action Policy as Code">
        <img src="https://img.shields.io/badge/NIST%20AI%20RMF-NYS%20Policy-1D4ED8?style=flat-square" alt="NIST AI RMF and NYS Policy">
      </p>
      <p>
        <a href="https://github.com/mt12edmo-lab/public-sector-ai-governance-gate">Repository</a> ·
        <a href="https://github.com/mt12edmo-lab/public-sector-ai-governance-gate/blob/main/examples/ai-system.blocked.yaml">Example blocked declaration</a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong>03 · What will it cost as usage grows?</strong></p>
      <p>
        <a href="https://github.com/mt12edmo-lab/ai-finops-unit-economics"><strong>AI FinOps Unit Economics</strong></a><br>
        Compares inference unit economics across AWS Bedrock, Azure OpenAI, and Google Cloud Vertex AI. Models how tiering, caching, and budget caps affect cost per 1,000 requests—and exports chargeback ledgers and gateway guardrails.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Multi--Cloud-AWS%20%7C%20Azure%20%7C%20GCP-1E293B?style=flat-square" alt="Multi-Cloud AWS Azure GCP">
        <img src="https://img.shields.io/badge/OpenTelemetry-Chargeback-0369A1?style=flat-square" alt="OpenTelemetry Chargeback">
      </p>
      <p>
        <a href="https://github.com/mt12edmo-lab/ai-finops-unit-economics">Repository</a> ·
        <a href="https://github.com/mt12edmo-lab/ai-finops-unit-economics/blob/main/examples/sample_report.html">Sample report (HTML)</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <p><strong>04 · Can teams &amp; AI agents maintain the codebase?</strong></p>
      <p>
        <a href="https://github.com/mt12edmo-lab/antigravity-repo-audit"><strong>Antigravity Repo Audit</strong></a><br>
        Audits repositories set up for Google Antigravity to catch misconfigured agent rules, oversized files, and missing verification commands. Runs in CI on both Governance Gate and RAG Assurance.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Zero--Dependency-Python%20CLI-1E293B?style=flat-square" alt="Zero-Dependency Python CLI">
        <img src="https://img.shields.io/badge/Google%20Antigravity-CI%20Audit-475569?style=flat-square" alt="Google Antigravity CI Audit">
      </p>
      <p>
        <a href="https://github.com/mt12edmo-lab/antigravity-repo-audit">Repository</a>
      </p>
    </td>
  </tr>
</table>

## More from the lab

- **[Zero-Build Firebase CMS](https://github.com/mt12edmo-lab/zero-build-firebase-cms)** — A hardened, $0/month static site and Firestore CMS starter for small public-sector or nonprofit teams, built without bundlers or npm dependencies. Includes a browser-based demo editor with no sign-in required. ([Live demo](https://mt12edmo-lab.github.io/zero-build-firebase-cms/))
