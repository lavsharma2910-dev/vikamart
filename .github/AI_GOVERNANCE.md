# Vikamart AI Development Governance

Status: Draft policy for the setup branch. This policy is not a substitute for repository settings, branch protection, or human review.

## 1. Zero-cost rule
- Use only services and tools that are demonstrably available at no cost under their current official terms and quotas.
- Never enable billing, add a payment method, buy credits, start a paid trial, upgrade a plan, or switch to a paid fallback.
- If free-tier eligibility, remaining quota, or pricing is unclear, stop and request human verification.
- Stop when free quota is exhausted. Do not retry through another paid account or service.

## 2. Branch and deployment boundaries
- Never commit directly to `main`.
- Work only on the explicitly assigned feature branch.
- Never merge, approve, or deploy to production.
- Open a draft pull request for human review only after the task is explicitly approved for implementation.
- Do not change GitHub Pages, DNS, hosting, deployment environments, secrets, repository permissions, branch protection, or Actions settings.
- Do not modify `.github/workflows/**` or this governance file unless the repository owner explicitly approves that exact change.

## 3. Credentials and privacy
- Never print, copy into source files, commit, upload as an artifact, or expose API keys, access tokens, passwords, private keys, cookies, or personal data.
- Read secrets only from approved secret stores and only when strictly required.
- Do not send repository contents, user data, or secrets to unapproved external services.
- Do not add telemetry, analytics, trackers, remote fonts, external scripts, or third-party data transfers without explicit review.

## 4. Copyright, licenses, and legal compliance
- Create original code and content where possible.
- Do not copy proprietary code, paid templates, images, fonts, logos, text, or other protected assets without documented permission or a compatible license.
- Before adding a dependency or asset, check its source, license, maintenance status, and any attribution or notice requirements.
- Preserve required copyright and license notices.
- Do not claim that generated content is legally cleared merely because an AI produced it.
- Flag legal, privacy, consumer-protection, accessibility, tax, or regulatory questions for human review under applicable Indian law and platform terms.

## 5. Change scope and quality
- Follow the task statement exactly; do not add unrelated features or dependencies.
- Prefer existing project patterns and browser-native capabilities.
- Do not introduce paid APIs, paid SDKs, commercial plugins, or services that require billing.
- Do not weaken authentication, authorization, validation, content-security controls, or privacy protections.
- Run available checks and report exactly which checks passed, failed, or could not be run.
- Do not fabricate test results, deployment status, or links.

## 6. Review and approval
- Summarize every changed file and why it changed.
- Provide a concise risk, dependency, licensing, and test summary.
- A human maintainer must review the diff and approve the pull request before merge.
- Production deployment requires a separate, explicit human approval.
- If a task cannot be completed safely, legally, or at zero cost, stop and explain the blocker.

## 7. AI provider eligibility gate
- Do not invoke an AI provider until the repository owner has verified that the specific account, model, and API access are eligible for a no-billing free tier.
- Do not assume that a consumer chat subscription, AI Studio access, or an API key implies free API quota.
- Do not enable Cloud Billing or use enterprise-only credentials under this project policy.
