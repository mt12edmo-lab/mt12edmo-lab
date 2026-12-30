# Mike Edmonds

I’m the **Practice Leader for AI & Modernization Services** at NYSTEC, based in the Albany, NY area. I lead a 30+ person consulting practice advising public-sector and healthcare organizations on applied AI, enterprise modernization, cloud architecture (AWS and Azure), data platforms (Snowflake), and enterprise integration (MuleSoft).

This is my personal lab. I build open-source reference implementations that show how teams can review AI releases, test the quality and safety of AI answers, and estimate operating costs before scaling.

## Featured projects

### Public Sector AI Governance Gate

A GitHub Action that checks release declarations for human oversight, sensitive-data isolation, a current model inventory, and a tested provider fallback. It checks that referenced evidence files are present and produces a readiness brief for human reviewers. [Repository](https://github.com/mt12edmo-lab/public-sector-ai-governance-gate) · [Example blocked release](https://github.com/mt12edmo-lab/public-sector-ai-governance-gate/blob/main/examples/ai-system.blocked.yaml)

### Secure Policy RAG Assurance

A Python CLI and GitHub Action that tests whether a document assistant retrieves only what the user is authorized to see, supports answers with citations, and declines out-of-scope questions. The sample scorecard shows a deterministic offline run using public policy excerpts and synthetic fixtures. [Repository](https://github.com/mt12edmo-lab/secure-policy-rag-assurance) · [Sample scorecard](https://github.com/mt12edmo-lab/secure-policy-rag-assurance#sample-executive-scorecard)

### AI FinOps Unit Economics

A simulator for comparing inference costs across AWS Bedrock, Azure OpenAI, and Google Cloud Vertex AI. It shows how model tiering and cache reuse affect cost per 1,000 requests, then estimates how many requests a budget policy would reroute or block. [Repository](https://github.com/mt12edmo-lab/ai-finops-unit-economics) · [Sample executive report](https://github.com/mt12edmo-lab/ai-finops-unit-economics/blob/main/examples/sample_report.html)

## More from the lab

- **Antigravity Repo Audit** flags common configuration problems and missing verification commands in repositories set up for Google Antigravity. I use it in CI for both Governance Gate and RAG Assurance. [Repository](https://github.com/mt12edmo-lab/antigravity-repo-audit)
- **Zero-Build Firebase CMS** is a static site and Firestore CMS starter designed for the Firebase free tier. The live demo includes a browser-based editor you can try without signing in. [Repository](https://github.com/mt12edmo-lab/zero-build-firebase-cms) · [Live demo](https://mt12edmo-lab.github.io/zero-build-firebase-cms/)

## Connect

[LinkedIn](https://www.linkedin.com/in/mike-edmonds-64063636/) · [NYSTEC](https://nystec.com)
