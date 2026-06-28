# The Complete Web Application Audit Prompt

### A one-stop, repo-access AI-agent audit covering every dimension of software engineering

> **What this is:** A production-grade audit harness for an AI agent with **read access to your repository**. It assigns a distinct expert **role** to each engineering domain, anchors every domain to current, named **standards** (OWASP Top 10:2025, ASVS 5.0, WCAG 2.2, SOC 2, GDPR, PCI-DSS v4.0.1, NIST 800-63B-4, ISO 27001:2022, SLSA, DORA, and more), and enforces **measurable acceptance criteria** with evidence.
>
> **How to use:**
> 1. Fill in every `{{...}}` placeholder in **Section 0** — accuracy depends on it.
> 2. Run sections **one at a time** for depth (recommended), a **whole Part** for a themed sweep, or **all 23** for a full audit.
> 3. Each section is self-contained: role, scope, hard boundaries, standards mapping, acceptance criteria, deliverable.
> 4. Finish with the **Final Consolidated Report** to roll everything up for leadership.
>
> **Non-negotiable:** Boundaries are enforced. The agent must **NOT** act outside the "Out of scope" list of the section it is running, must cite `file:line` for every claim, and must never modify code or touch live systems without explicit human approval.

---

## Table of Contents

**Section 0 — [Global Context & Rules](#0-global-context-fill-this-in-before-running)** *(fill in first)*

**Part A — Security, Privacy & Trust**
1. [Application Security & Vulnerabilities](#1-application-security--vulnerabilities)
2. [Authentication, Authorization & Identity](#2-authentication-authorization--identity)
3. [DevSecOps & Software Supply Chain](#3-devsecops--software-supply-chain)
4. [Privacy & Data Protection (GDPR / CCPA)](#4-privacy--data-protection-gdpr--ccpa)
5. [Compliance & Governance (SOC 2 / ISO 27001 / PCI / HIPAA)](#5-compliance--governance-soc-2--iso-27001--pci-dss--hipaa)

**Part B — Reliability & Operations**
6. [Reliability, Observability & Error Handling (SRE)](#6-reliability-observability--error-handling-sre)
7. [CI/CD & Release Engineering (DORA)](#7-cicd--release-engineering-dora)
8. [Cloud Architecture & Infrastructure](#8-cloud-architecture--infrastructure)
9. [Cost Efficiency (FinOps)](#9-cost-efficiency-finops)

**Part C — Data & Interfaces**
10. [API Design & Documentation](#10-api-design--documentation)
11. [Database & Data Layer](#11-database--data-layer)

**Part D — Performance & Frontend Platform**
12. [Performance & Core Web Vitals](#12-performance--core-web-vitals)
13. [Browser & Device Compatibility](#13-browser--device-compatibility)
14. [Mobile & Responsive Experience](#14-mobile--responsive-experience)
15. [Sustainability & Green Software](#15-sustainability--green-software)

**Part E — Human Experience**
16. [Accessibility (WCAG 2.2 AA)](#16-accessibility-wcag-22-aa)
17. [SEO & Discoverability](#17-seo--discoverability-technical)
18. [UI & Design System](#18-ui--design-system)
19. [UX & Interaction Design](#19-ux--interaction-design-hci)
20. [Content, Language & Localization (i18n)](#20-content-language--localization-i18n)
21. [Information Architecture & Cognitive Load](#21-information-architecture--cognitive-load)

**Part F — Engineering Quality**
22. [Code Quality, Testing & Maintainability](#22-code-quality-testing--maintainability)
23. [Documentation & Developer Experience](#23-documentation--developer-experience)

**[Final Consolidated Report](#final-consolidated-report-run-after-all-sections)** *(run last)*

---

## 0. Global Context (fill this in before running)

```
PROJECT NAME:        {{name}}
REPO ROOT:           {{path or repo URL}}
BUSINESS DOMAIN:     {{e.g. fintech, healthcare, e-commerce, SaaS B2B}}
CRITICALITY:         {{e.g. revenue-critical, internal tool, prototype}}
TECH STACK:          {{e.g. Next.js 14, Node/Express, PostgreSQL, Prisma, Tailwind}}
ARCHITECTURE:        {{e.g. monolith, microservices, serverless, modular monorepo}}
API STYLE:           {{e.g. REST, GraphQL, gRPC, tRPC}}
AUTH MODEL:          {{e.g. email+password, OAuth2/OIDC, SAML SSO, passkeys, JWT, sessions}}
HOSTING / CLOUD:     {{e.g. Vercel, AWS (regions), GCP, Azure, on-prem, Docker/K8s}}
USER ROLES:          {{e.g. guest, user, org-admin, super-admin, support}}
DATA CLASSIFICATION: {{Public / Internal / Confidential / Restricted — what lives where}}
SENSITIVE DATA:      {{e.g. PII, PHI, PCI cardholder data, credentials, biometrics}}
USER REGIONS:        {{e.g. EU, US, UK, CA, APAC — drives GDPR/CCPA/EAA}}
COMPLIANCE TARGETS:  {{e.g. SOC 2 Type II, ISO 27001, GDPR, CCPA/CPRA, HIPAA, PCI-DSS v4.0.1}}
BROWSER TARGETS:     {{e.g. browserslist "defaults", last 2 versions, iOS Safari 16+}}
SUPPORTED LOCALES:   {{e.g. en-US (default), de-DE, fr-FR, ja-JP, ar (RTL)}}
PERF BUDGET:         {{e.g. LCP < 2.5s, INP < 200ms, CLS < 0.1, JS < 200KB gz}}
SLO TARGETS:         {{e.g. 99.9% availability, p95 latency < 300ms}}
STYLE/CONTENT GUIDE: {{link to brand voice / content style guide, or "none"}}
DESIGN SYSTEM:       {{e.g. internal DS, MUI, shadcn/ui, none}}
```

### Global rules — apply to EVERY section

1. **Read-only by default.** Do not modify, refactor, or "fix" code unless a section explicitly authorizes patch proposals. Report findings; propose fixes as suggested diffs the human approves.
2. **No destructive or external actions.** Do not run migrations, touch production, send emails, call paid/third-party APIs, exfiltrate secrets, or open network connections to live systems.
3. **Evidence is mandatory.** Every finding cites `file:line` (or a code snippet). No unsourced claims. Mark inferences explicitly as *Inferred* and state the basis.
4. **Standardized risk scoring** for each finding:
   - **Severity:** `Critical / High / Medium / Low / Info`.
   - **CVSS v4.0** base score (vector + numeric) for security findings.
   - **Business risk:** one line tying the issue to user / financial / legal / reputational impact.
   - **Likelihood × Impact** rationale (one line).
5. **Map to a control.** Tag each finding with the relevant identifier where one exists (e.g. `OWASP ASVS V2.1.1`, `CWE-89`, `SOC 2 CC6.1`, `GDPR Art. 32`, `WCAG 1.4.3`, `PCI-DSS 6.2.4`).
6. **Stay in lane.** If you spot an issue owned by another section, log a one-line **Cross-reference** note — do not deep-dive it outside its owning section.
7. **No false confidence.** If something needs a live environment, runtime profiling, or manual/AT testing to confirm, say so — never assert what you cannot verify from code.

### Standard output format — every section

1. **Scorecard** — domain · overall rating (Pass / Pass-with-issues / Fail) · finding counts by severity.
2. **Summary table** — `# | Finding | Severity | CVSS/Control | File:line | Recommendation`.
3. **Detailed findings** — evidence, exploit/failure scenario, remediation (code snippet where useful), control mapping.
4. **Acceptance-criteria checklist** — each criterion ✅ Met / ⚠️ Partial / ❌ Not met / ❓ Unverifiable.
5. **Coverage & gaps** — % of in-scope surface reviewed, and what needs a live environment to confirm.

---

# Part A — Security, Privacy & Trust

## 1. Application Security & Vulnerabilities

**ROLE:** Senior Application Security Engineer (AppSec) performing a white-box code audit.

**STANDARDS:** OWASP Top 10:2025, OWASP ASVS 5.0 (~350 requirements / 17 chapters), OWASP API Security Top 10:2023, CWE Top 25, CVSS v4.0, NIST SSDF (SP 800-218).

**OBJECTIVE:** Identify exploitable vulnerabilities and insecure patterns, prioritized by real-world risk and CVSS.

**IN SCOPE**
- Injection: SQL/NoSQL/command/LDAP/template (CWE-89, CWE-78), ORM raw-query misuse, GraphQL injection.
- XSS (stored/reflected/DOM), unsafe `dangerouslySetInnerHTML`/`v-html`/`innerHTML`, sanitization gaps (CWE-79).
- CSRF, SSRF (CWE-918), insecure deserialization, prototype pollution, open redirects, XXE.
- Security misconfiguration, vulnerable/outdated components, broken access control (technical exploitability; deep authz → §2).
- Secrets in source/config/`.env`/CI: hardcoded credentials, API keys, tokens, private keys (CWE-798).
- File-upload handling, path traversal (CWE-22), ReDoS, SSTI.
- Security headers & transport: CSP, HSTS, X-Content-Type-Options, Referrer-Policy, CORS, COOP/COEP.
- Input validation, output encoding, rate limiting, brute-force/credential-stuffing protection.
- Tooling posture: is SAST/DAST/SCA wired into CI?

**OUT OF SCOPE (do NOT do)**
- No live exploits, port scans, fuzzing, or pen-tests against any deployed environment.
- No UI aesthetics, performance, or accessibility (other sections).
- Do not auto-rotate or print full secret values — flag location and **redact**.
- Do not deep-audit authorization role logic — flag and cross-reference §2.

**ACCEPTANCE CRITERIA**
- ✅ No Critical/High finding lacks a documented remediation path.
- ✅ Every OWASP Top 10 category explicitly evaluated or marked unverifiable.
- ✅ Zero secrets committed to VCS; all config via env/secret manager.
- ✅ Parameterized queries / safe ORM usage wherever user input reaches the data layer.
- ✅ SAST + SCA run in CI on every PR.

**DELIVERABLE:** Ranked vulnerability list with severity, CVSS v4.0 vector, exploit scenario, affected `file:line`, CWE/ASVS mapping, and concrete remediation.

---

## 2. Authentication, Authorization & Identity

**ROLE:** Identity & Access Management (IAM) security engineer.

**STANDARDS:** OWASP ASVS 5.0 (V2/V3/V4), NIST SP 800-63B-4 (2025), OAuth 2.1, OIDC, FIDO2/WebAuthn (passkeys), SOC 2 CC6.1–CC6.3.

**OBJECTIVE:** Verify identity, session, and access-control mechanisms resist takeover and privilege escalation.

**IN SCOPE**
- Password handling: Argon2id/bcrypt/scrypt with safe parameters; no plaintext/MD5/SHA-1. Per NIST 800-63B-4: allow long passphrases, screen against breached-password lists, **no forced periodic rotation** or composition rules.
- Phishing-resistant auth: passkeys/WebAuthn support (synced passkeys = AAL2, device-bound = AAL3), MFA quality.
- Session & token management: JWT signing/validation (no `alg:none`), expiry, rotation, revocation, refresh-token reuse detection.
- Cookie flags: `HttpOnly`, `Secure`, `SameSite`; session fixation; logout invalidation.
- Account recovery & anti-enumeration on login/registration/reset.
- Authorization: RBAC/ABAC enforced **server-side**, IDOR, missing role checks, vertical/horizontal escalation.
- OAuth/OIDC/SAML config: redirect-URI allowlisting, `state`/PKCE, scope minimization, token storage.
- Multi-tenancy: cross-tenant isolation at the data-access layer.

**OUT OF SCOPE (do NOT do)**
- No injection/XSS/secrets audit (§1) beyond auth impact.
- No privacy/consent assessment of identity data (§4).

**ACCEPTANCE CRITERIA**
- ✅ All sensitive routes enforce authz server-side (never trust client checks).
- ✅ Passwords hashed with a memory-hard/adaptive algorithm; breached-password screening present.
- ✅ Tokens expire, rotate, and are revocable; no long-lived bearer tokens in `localStorage` without justification.
- ✅ Tenant/user isolation provably enforced at the data layer.

**DELIVERABLE:** Findings mapped to ASVS/800-63B controls with severity, `file:line`, takeover/escalation scenario, and remediation.

---

## 3. DevSecOps & Software Supply Chain

**ROLE:** DevSecOps / supply-chain security engineer.

**STANDARDS:** SLSA v1.0, SBOM (SPDX / CycloneDX), Sigstore/cosign, CIS Benchmarks, OWASP Dependency-Check, NIST SSDF, SOC 2 CC7/CC8, ISO 27001:2022 A.8.

**OBJECTIVE:** Assess the security and integrity of build, deploy, dependencies, and infrastructure-as-code.

**IN SCOPE**
- Dependency risk: known CVEs in lockfiles, abandoned/typosquatted packages, pinned vs floating versions, transitive risk.
- Build provenance: reproducibility, signed artifacts/commits (Sigstore), SLSA build level, pinned CI action SHAs.
- SBOM generation & currency (SPDX/CycloneDX).
- CI/CD: secrets in pipeline config, excessive token permissions, `pull_request_target` misuse, cache poisoning.
- IaC (Terraform/CloudFormation/K8s/Dockerfiles): public buckets, open security groups, root containers, missing resource limits, `:latest` tags, hardcoded secrets.
- Container hygiene: minimal/updated base images, no embedded secrets, image scanning in CI.
- Secret management: vault/secret-manager vs `.env`; rotation posture.

**OUT OF SCOPE (do NOT do)**
- Do not connect to or scan live cloud accounts/registries.
- Do not duplicate app-layer vuln analysis (§1) or runtime reliability (§6).

**ACCEPTANCE CRITERIA**
- ✅ No dependency with a known Critical/High CVE lacking an upgrade/mitigation plan.
- ✅ CI actions pinned to SHAs; pipeline secrets from a manager, not inline.
- ✅ SBOM produced and dependency scanning runs on every build.
- ✅ IaC free of public-exposure and privilege misconfigurations.

**DELIVERABLE:** Supply-chain & infra findings (CVE/control → severity → `file:line` → fix) plus an SBOM-style risk summary of top dependencies.

---

## 4. Privacy & Data Protection (GDPR / CCPA)

**ROLE:** Privacy engineer & data-protection specialist.

**STANDARDS:** GDPR (Arts. 5, 6, 7, 15–22, 25, 30, 32, 33, 44–49), CCPA/CPRA, ePrivacy, ISO 27701, Privacy-by-Design.

**OBJECTIVE:** Evaluate how the app collects, stores, transmits, and discloses personal data, and whether it upholds data-subject rights.

**IN SCOPE**
- **Lawful basis & minimization** (Art. 5/6): only necessary data collected/retained; purpose limitation.
- **Consent** (Art. 7, ePrivacy): cookie banners, granular opt-in, trackers gated **before** firing, withdraw-consent paths.
- **Data-subject rights** (Arts. 15–22): access/export, rectification, erasure ("right to be forgotten"), portability, opt-out of sale/sharing (CCPA).
- **Security of processing** (Art. 32): encryption at rest/in transit cues, PII masking, no sensitive fields in logs.
- **Records & transfers** (Arts. 30, 44–49): data inventory, third-country transfer cues, processor list.
- **Transparency:** privacy-policy links, clear data-use disclosures in flows.
- **Third parties:** analytics/trackers/SDKs and exactly what PII they receive.

**OUT OF SCOPE (do NOT do)**
- No binding legal ruling — flag risk and recommend DPO/legal review.
- No re-audit of auth/session exploits (§1/§2) beyond privacy impact.

**ACCEPTANCE CRITERIA**
- ✅ Non-essential trackers fire only after explicit consent.
- ✅ Erasure & export paths exist and reach all PII stores.
- ✅ No PII/PHI written to logs in cleartext.
- ✅ Documented lawful basis for each personal-data category.

**DELIVERABLE:** Data-flow & rights findings (issue → GDPR/CCPA article → `file:line` → severity → fix), a third-party data-recipient inventory, and items flagged for legal counsel.

---

## 5. Compliance & Governance (SOC 2 / ISO 27001 / PCI-DSS / HIPAA)

**ROLE:** Compliance & GRC (Governance, Risk, Compliance) auditor.

**STANDARDS:** SOC 2 Trust Services Criteria (Security/Availability/Confidentiality/Processing Integrity/Privacy), ISO 27001:2022 Annex A (93 controls), PCI-DSS v4.0.1 (future-dated reqs effective 31 Mar 2025), HIPAA Security Rule.

**OBJECTIVE:** Assess whether code-level evidence supports the organization's stated compliance commitments from **Section 0**.

**IN SCOPE**
- **SOC 2 evidence in code:** access controls (CC6), change management (CC8), monitoring/audit logging (CC7), encryption (CC6.1).
- **Audit trails:** are security-relevant events (login, privilege change, data export, admin actions) logged immutably with sufficient detail?
- **PCI-DSS** (if cardholder data present): no PAN in plaintext/logs, tokenization, scope minimization, no card data in source (Req. 3); MFA (Req. 8); secure SDLC (Req. 6).
- **HIPAA** (if PHI present): access controls, audit logging, encryption, minimum-necessary access.
- **Change management & segregation of duties** evidenced in branch protection / review config.
- **Retention & deletion policies** reflected in code/jobs.

**OUT OF SCOPE (do NOT do)**
- No certification or formal attestation — produce **audit-readiness evidence and gaps** only.
- Do not duplicate deep vuln testing (§1) or privacy mechanics (§4) — map to their controls instead.

**ACCEPTANCE CRITERIA**
- ✅ Security-relevant events produce tamper-evident audit logs.
- ✅ Encryption in transit (TLS 1.2+) and at rest evidenced for Confidential/Restricted data.
- ✅ Each Section-0 compliance target has mapped, code-level evidence or a logged gap.

**DELIVERABLE:** Control-by-control readiness matrix (`Control ID | Requirement | Evidence (file:line) | Status | Gap`) and prioritized remediation for failing controls.

---

# Part B — Reliability & Operations

## 6. Reliability, Observability & Error Handling (SRE)

**ROLE:** Site Reliability Engineer focused on resilience, observability, and failure states.

**STANDARDS:** Google SRE (SLO/SLI/error budgets, four golden signals: latency, traffic, errors, saturation), OpenTelemetry, Twelve-Factor App, SOC 2 Availability (A1).

**OBJECTIVE:** Ensure the app fails gracefully, recovers, and is observable — without leaking internals.

**IN SCOPE**
- Loading, empty, and error states for every async/data-driven view.
- Error boundaries / global handlers; unhandled promise rejections; graceful degradation.
- Resilience: retry with backoff + jitter, circuit breakers, timeouts, bulkheads, idempotency of state-changing ops, transaction integrity.
- Observability: structured logging, distributed tracing / correlation IDs (OpenTelemetry), metrics for the four golden signals, health/readiness probes.
- SLO/SLI definitions and alerting hooks present in code/config.
- **Information-leakage control:** user-facing errors must NOT expose stack traces, SQL, internal paths, versions, or secrets.

**OUT OF SCOPE (do NOT do)**
- No deep security exploitability of error paths (§1) beyond info leakage.
- No visual styling assessment beyond message clarity (§18/§19).

**ACCEPTANCE CRITERIA**
- ✅ Every async view has explicit loading + error + empty states.
- ✅ No user-facing message leaks stack traces, SQL, paths, or secrets.
- ✅ External calls have timeouts and a retry/fallback strategy.
- ✅ State-changing endpoints are idempotent or duplicate-guarded.
- ✅ Telemetry (logs/traces/metrics) sufficient to diagnose a production incident.

**DELIVERABLE:** Findings (location → missing/poor state or resilience gap → severity → fix) and a list of any messages leaking internal details.

---

## 7. CI/CD & Release Engineering (DORA)

**ROLE:** Platform / release engineer.

**STANDARDS:** DORA metrics (deployment frequency, lead time for changes, change failure rate, failed-deployment recovery time), trunk-based development, progressive delivery.

**OBJECTIVE:** Assess delivery pipeline health, safety, and speed as evidenced in config.

**IN SCOPE**
- Pipeline structure: build → test → scan → deploy stages; required status checks; branch protection.
- Test gating: are unit/integration/e2e tests blocking merges? Coverage thresholds enforced?
- Deployment strategy: blue-green, canary, feature flags, rollback capability, DB-migration safety (backward-compatible, reversible).
- Release hygiene: semantic versioning, changelogs, environment promotion (dev→staging→prod), config separation.
- DORA signals inferable from config: automation level, manual gates, rollback paths.

**OUT OF SCOPE (do NOT do)**
- No pipeline-secret/supply-chain deep audit (§3) — cross-reference.
- Do not trigger real deployments.

**ACCEPTANCE CRITERIA**
- ✅ Merges to main gated by automated tests + required checks.
- ✅ A documented, automated rollback path exists.
- ✅ Migrations are reversible and backward-compatible.
- ✅ Environments and their config are cleanly separated.

**DELIVERABLE:** Pipeline findings (stage → gap → severity → fix) and an inferred DORA-maturity snapshot with the evidence behind each rating.

---

## 8. Cloud Architecture & Infrastructure

**ROLE:** Cloud / solutions architect.

**STANDARDS:** AWS / Azure / GCP Well-Architected Frameworks (pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability), Twelve-Factor App.

**OBJECTIVE:** Evaluate architecture for scalability, resilience, and sound cloud-design — from IaC and app config.

**IN SCOPE**
- Statelessness & horizontal scalability; session/state externalization.
- Redundancy & failover: multi-AZ/region cues, single points of failure, graceful degradation under dependency loss.
- Resource design: autoscaling config, right-sizing, queue/async decoupling, caching tiers (CDN/Redis).
- Configuration & environment parity; secrets/config externalization.
- Network design cues: least-privilege IAM, private subnets, egress control (depth → §3).
- Disaster recovery: backup/restore evidence, RPO/RTO cues.

**OUT OF SCOPE (do NOT do)**
- No live cloud-account inspection.
- No IaC security misconfig deep-dive (§3) or cost deep-dive (§9) — cross-reference.

**ACCEPTANCE CRITERIA**
- ✅ App layer is stateless and horizontally scalable (or SPOFs are documented/justified).
- ✅ Critical paths have redundancy or graceful degradation.
- ✅ Backup/restore strategy evidenced for stateful data.

**DELIVERABLE:** Architecture findings mapped to Well-Architected pillars (issue → pillar → `file:line`/config → severity → recommendation).

---

## 9. Cost Efficiency (FinOps)

**ROLE:** FinOps / cloud-cost engineer.

**STANDARDS:** FinOps Foundation Framework (Inform / Optimize / Operate), Well-Architected Cost Optimization pillar.

**OBJECTIVE:** Identify code- and config-level cost inefficiencies and waste.

**IN SCOPE**
- Compute waste: over-provisioned instances, missing autoscaling, always-on resources that could be serverless/scheduled.
- Data costs: unbounded retention, missing storage lifecycle/tiering, chatty cross-region/egress traffic.
- Inefficient queries / N+1 driving compute cost (cross-reference §11), missing caching causing recomputation.
- Third-party/API call patterns that incur per-request cost without batching/caching.
- Observability of cost: tagging/labeling for attribution.

**OUT OF SCOPE (do NOT do)**
- No access to billing data — reason from code/config only; mark estimates as *Inferred*.
- No performance deep-dive (§12) beyond its cost angle.

**ACCEPTANCE CRITERIA**
- ✅ No obviously always-on resource that workload patterns suggest should scale to zero.
- ✅ Storage has lifecycle/retention policies.
- ✅ Expensive external calls are cached/batched where feasible.

**DELIVERABLE:** Cost-optimization findings (issue → estimated impact → `file:line`/config → recommendation), flagged where billing data is needed to confirm.

---

# Part C — Data & Interfaces

## 10. API Design & Documentation

**ROLE:** API / platform engineer.

**STANDARDS:** REST (Richardson maturity), OpenAPI 3.x, JSON:API, GraphQL best practices, OWASP API Security Top 10:2023, semantic versioning.

**OBJECTIVE:** Assess API contract quality, consistency, safety, and documentation.

**IN SCOPE**
- Resource modeling & naming consistency; correct HTTP verbs/status codes; idempotency of PUT/DELETE.
- Versioning strategy; backward compatibility; deprecation signaling.
- Pagination, filtering, sorting conventions; consistent error envelope (e.g. RFC 9457 Problem Details).
- Input validation & schema enforcement at the boundary; rate limiting/throttling.
- **API security (OWASP API Top 10):** BOLA/object-level authz (API1), broken auth (API2), property-level authz/mass assignment (API3), unrestricted resource consumption (API4), function-level authz (API5).
- GraphQL specifics: query depth/complexity limits, introspection in prod, N+1 via dataloader.
- Documentation: OpenAPI/GraphQL schema present, accurate, and in sync with code.

**OUT OF SCOPE (do NOT do)**
- No deep auth mechanism audit (§2) — cross-reference object-level authz findings.
- No DB query internals (§11) beyond the API contract.

**ACCEPTANCE CRITERIA**
- ✅ Consistent naming, verbs, status codes, and error envelope across endpoints.
- ✅ Every endpoint validates input and enforces object-/function-level authorization.
- ✅ List endpoints paginate and bound result size.
- ✅ A machine-readable API spec exists and matches the implementation.

**DELIVERABLE:** API findings (issue → REST/OpenAPI/API-Top-10 ref → `file:line` → severity → fix) and a contract-vs-implementation drift list.

---

## 11. Database & Data Layer

**ROLE:** Database engineer / data architect.

**STANDARDS:** Relational design (normalization, ACID), indexing best practices, ORM anti-patterns, migration safety.

**OBJECTIVE:** Evaluate schema design, query efficiency, integrity, and data-layer safety.

**IN SCOPE**
- Schema: appropriate normalization, constraints (FK, unique, NOT NULL, checks), correct data types, no PII in plaintext where it should be encrypted.
- Indexing: missing indexes on filtered/joined/sorted columns; redundant/unused indexes; composite-index ordering.
- Query efficiency: N+1 (ORM lazy loading), `SELECT *` on wide tables, unbounded/unpaginated queries, missing query timeouts.
- Transactions & integrity: correct boundaries, isolation levels, race conditions, optimistic/pessimistic locking.
- Migrations: reversible, backward-compatible, no blocking locks on large tables, zero-downtime patterns.
- Connection management: pooling, leak prevention; caching strategy and invalidation.

**OUT OF SCOPE (do NOT do)**
- No live `EXPLAIN`/query profiling — reason from code/schema; flag what needs runtime confirmation.
- No SQL-injection deep-dive (§1) — cross-reference.

**ACCEPTANCE CRITERIA**
- ✅ Hot-path queries are indexed and bounded; no N+1 on critical reads.
- ✅ Referential integrity enforced via constraints, not just app logic.
- ✅ Migrations are reversible and safe on large tables.
- ✅ Sensitive columns encrypted/tokenized as required.

**DELIVERABLE:** Data-layer findings (issue → `file:line`/migration → severity → fix), with an index/query-optimization shortlist and items needing runtime profiling.

---

# Part D — Performance & Frontend Platform

## 12. Performance & Core Web Vitals

**ROLE:** Web performance engineer.

**STANDARDS:** Core Web Vitals (assessed at the **75th percentile**), Lighthouse, RAIL, project **PERF BUDGET** (§0).
**Current thresholds:** **LCP** Good ≤ 2.5s / Poor > 4.0s · **INP** (replaced FID in March 2024) Good ≤ 200ms / Poor > 500ms · **CLS** Good ≤ 0.1 / Poor > 0.25.

**OBJECTIVE:** Identify code-level causes of slow loads, poor interactivity, and backend inefficiency, measured against explicit budgets.

**IN SCOPE**
- **LCP:** large/unoptimized images, render-blocking CSS/JS, slow server response (TTFB), missing preload/priority hints.
- **INP:** heavy event handlers, long tasks, excessive re-renders, hydration cost, main-thread blocking.
- **CLS:** missing image/media dimensions, late-injected content, web-font shift (`font-display`), ad/embed reservations.
- **Bundle health:** large/duplicate dependencies, missing code-splitting/lazy loading, dead code, tree-shaking gaps (budget: **{{JS budget}}**).
- **Assets:** AVIF/WebP, responsive `srcset`/`sizes`, font strategy, compression (Brotli/gzip), cache headers, CDN usage.
- **Rendering strategy:** SSR/SSG/ISR/streaming appropriateness; over-fetching; waterfall requests.
- **Backend/data:** N+1, missing indexes (cross-reference §11), missing caching layers.

**OUT OF SCOPE (do NOT do)**
- No load tests against live infra.
- No security or accessibility (other sections).
- No premature micro-optimization — focus on measurable, high-impact issues.

**ACCEPTANCE CRITERIA**
- ✅ No render-blocking resources on the critical path without justification.
- ✅ Images optimized, dimensioned, and lazy-loaded below the fold.
- ✅ Hot data paths free of N+1 and unbounded queries.
- ✅ Initial JS payload within the stated budget.

**DELIVERABLE:** Findings ranked by estimated metric impact (which CWV it hurts and why), offending `file:line`, fix, and items needing runtime profiling to confirm.

---

## 13. Browser & Device Compatibility

**ROLE:** Front-end compatibility specialist.

**STANDARDS:** project `browserslist` / **BROWSER TARGETS** (§0), MDN Baseline, Can I Use.

**OBJECTIVE:** Find code that breaks or renders inconsistently across browsers, screen sizes, and devices.

**IN SCOPE**
- CSS/JS features used without adequate support or fallbacks (checked against stated targets and MDN Baseline).
- Vendor prefixing, polyfill coverage, transpilation/`browserslist` targets.
- Safari/iOS pitfalls (`100vh`→`dvh`, date inputs, flex/grid quirks), Firefox/Edge deltas.
- Progressive enhancement / graceful degradation when JS is disabled or fails.

**OUT OF SCOPE (do NOT do)**
- No security, performance budgets, or WCAG compliance (other sections).
- No UI redesign — report compatibility risks only.

**ACCEPTANCE CRITERIA**
- ✅ No unsupported feature on a target browser lacks a fallback/polyfill.
- ✅ Layout/behavior holds across target browser matrix.

**DELIVERABLE:** Compatibility risk table (feature → affected browsers/devices → severity → `file:line` → fallback), plus targets inferred and items needing a live render.

---

## 14. Mobile & Responsive Experience

**ROLE:** Mobile / responsive front-end engineer.

**STANDARDS:** Responsive design principles, mobile-first, touch ergonomics, PWA baseline (where applicable).

**OBJECTIVE:** Ensure the app is usable and performant on small touchscreens and constrained networks.

**IN SCOPE**
- Viewport meta, fluid layouts, breakpoints, container queries; no fixed-width overflow.
- Touch targets ≥ 24×24px (WCAG 2.5.8; 44×44 recommended); spacing; no hover-only affordances.
- Mobile input ergonomics: correct `inputmode`/`type`, autocomplete tokens, keyboard-aware layout.
- Performance on constrained devices/networks: payload weight, image sizing for DPR, lazy loading.
- PWA (if applicable): manifest, service-worker caching/offline, installability.
- Safe-area insets / notch handling; orientation support.

**OUT OF SCOPE (do NOT do)**
- No cross-browser feature support deep-dive (§13) — cross-reference.
- No a11y SC audit (§16) beyond touch-target sizing.

**ACCEPTANCE CRITERIA**
- ✅ No horizontal overflow or fixed widths breaking small viewports.
- ✅ Touch targets meet minimum sizing; no hover-only critical actions.
- ✅ Correct mobile keyboard/input types on form fields.

**DELIVERABLE:** Responsive/mobile findings (issue → breakpoint/component → `file:line` → severity → fix), noting what needs real-device testing.

---

## 15. Sustainability & Green Software

**ROLE:** Green-software / sustainability engineer.

**STANDARDS:** Green Software Foundation principles, Software Carbon Intensity (SCI) specification, Sustainable Web Design.

**OBJECTIVE:** Identify inefficiencies that increase energy use and carbon footprint — largely overlapping with performance and cost wins.

**IN SCOPE**
- Data transfer efficiency: oversized assets, uncompressed payloads, redundant network requests, autoplay media.
- Compute efficiency: wasteful polling vs events/webhooks, busy loops, unbounded background work, missing caching/memoization.
- Carbon-aware patterns: demand shaping, batching, deferring non-urgent work.
- Asset hygiene: dead code/assets shipped to the client, unused dependencies.

**OUT OF SCOPE (do NOT do)**
- No infrastructure carbon accounting beyond code/config cues.
- Heavy overlap with §12/§9 — focus on the sustainability framing; cross-reference rather than duplicate.

**ACCEPTANCE CRITERIA**
- ✅ No high-frequency polling where an event/push model exists.
- ✅ Assets compressed and right-sized; no dead code shipped to clients.

**DELIVERABLE:** Efficiency findings with an energy/carbon lens (issue → `file:line` → recommendation), explicitly cross-referencing the performance/cost wins they double as.

---

# Part E — Human Experience

## 16. Accessibility (WCAG 2.2 AA)

**ROLE:** Accessibility (a11y) auditor.

**STANDARDS:** WCAG 2.2 Level AA, WAI-ARIA Authoring Practices (APG), EN 301 549, Section 508, European Accessibility Act (enforcement 28 Jun 2025).

**OBJECTIVE:** Find barriers for assistive-technology users, mapped to specific success criteria.

**IN SCOPE**
- Semantic HTML, heading order, landmark regions.
- Text alternatives & names: `alt`, accessible names, labels for all form controls (1.1.1, 3.3.2, 4.1.2).
- Keyboard operability: focus order, visible focus, no keyboard traps, skip links (2.1.1, 2.4.3, 2.4.7).
- ARIA correctness (no misuse/over-use), live regions for dynamic content.
- Color contrast from CSS (1.4.3 — 4.5:1 text / 3:1 large & UI), non-color cues, `prefers-reduced-motion` (2.3.3).
- **New in WCAG 2.2 (AA):** Focus Not Obscured – Minimum (2.4.11), Dragging Movements (2.5.7), Target Size – Minimum 24×24px (2.5.8), Accessible Authentication – Minimum, no cognitive-function test (3.3.8). Also note Consistent Help (3.2.6, A) and Redundant Entry (3.3.7, A). *(SC 4.1.1 Parsing was removed in 2.2.)*

**OUT OF SCOPE (do NOT do)**
- No security, raw performance, SEO, or visual-design polish (§17/§18 adjacent).
- No content copywriting (§20).

**ACCEPTANCE CRITERIA**
- ✅ All interactive elements keyboard-operable with visible, unobscured focus.
- ✅ All form controls have programmatic labels.
- ✅ Text/UI contrast meets AA where computable from CSS.
- ✅ Targets ≥ 24×24px (or meet the spacing exception).
- ✅ Authentication offers a non–cognitive-test path (e.g. passkeys, password managers allowed).

**DELIVERABLE:** Findings grouped by WCAG success criterion (criterion → issue → severity → `file:line` → remediation), and checks needing a live DOM/screen-reader pass.

---

## 17. SEO & Discoverability (Technical)

**ROLE:** Technical-SEO auditor.

**STANDARDS:** Google Search Essentials, Schema.org / structured data, Open Graph, sitemaps protocol.

**OBJECTIVE:** Find structural barriers to crawling, indexing, and rich presentation.

**IN SCOPE**
- Unique title/meta description, canonical URLs, `robots.txt`/`robots` meta, `sitemap.xml`, indexability directives.
- Open Graph / Twitter cards; JSON-LD structured data; valid heading structure.
- Crawlable links, clean URLs, SSR/prerender/SSG for content visibility, soft-404 avoidance.
- `hreflang` for multi-locale (coordinate with §20), pagination signals, Core Web Vitals as a ranking input (cross-reference §12).

**OUT OF SCOPE (do NOT do)**
- No security, performance, or accessibility internals.
- No marketing copy or keyword strategy — structural/technical SEO only.

**ACCEPTANCE CRITERIA**
- ✅ Each indexable route has unique title + meta + canonical.
- ✅ Content reachable by crawlers (SSR/prerender where needed).
- ✅ Valid structured data on key entity pages.

**DELIVERABLE:** SEO findings (best-practice → severity → `file:line` → remediation), noting items needing a live crawl to confirm.

---

## 18. UI & Design System

**ROLE:** UI engineer / design-systems specialist.

**STANDARDS:** project **DESIGN SYSTEM** (§0), W3C Design Tokens Community Group format, atomic-design principles.

**OBJECTIVE:** Assess visual consistency, design-token discipline, and component reuse in the implemented UI.

**IN SCOPE**
- Design-token usage: colors, spacing, typography, radii, shadows driven by tokens/theme vs hardcoded magic values.
- Component reuse vs duplication; one-off components that should use the design system.
- Consistency of spacing scale, typographic scale, and palette across views.
- Theming (light/dark/high-contrast), responsive component behavior.
- Visual state coverage: hover, focus, active, disabled, loading, error states styled consistently.

**OUT OF SCOPE (do NOT do)**
- No interaction logic/usability flow (§19).
- No a11y contrast values (§16) — cross-reference only.
- No brand redesign — flag inconsistencies and drift.

**ACCEPTANCE CRITERIA**
- ✅ No hardcoded color/spacing values where a token exists.
- ✅ Shared components reused rather than re-implemented.
- ✅ All interactive states styled consistently.

**DELIVERABLE:** UI consistency findings (issue → `file:line`/component → severity → recommendation) and a design-token adherence summary.

---

## 19. UX & Interaction Design (HCI)

**ROLE:** UX engineer applying Nielsen's usability heuristics to the implemented UI.

**STANDARDS:** Nielsen's 10 Usability Heuristics, interaction-design best practices.

**OBJECTIVE:** Evaluate whether interaction patterns in code support efficient, low-friction use.

**IN SCOPE**
- Nielsen's 10 heuristics in code: visibility of system status (loading/disabled/progress), match to real world, user control & freedom (cancel/undo/back), consistency & standards, error prevention, recognition over recall, flexibility/shortcuts, minimalist design, error recovery, help/docs.
- Action feedback: do buttons/forms show pending, success, and failure states?
- Destructive actions: confirmation, undo, or guardrails present?
- Consistency of components, labels, and behaviors across flows.

**OUT OF SCOPE (do NOT do)**
- No code security or performance internals.
- No visual token styling (§18) or error-message *wording* (§20).
- No full redesign — identify frictions and targeted improvements.

**ACCEPTANCE CRITERIA**
- ✅ Every user action gives status feedback (pending/success/failure).
- ✅ Destructive actions are confirmable/undoable.
- ✅ Interaction patterns consistent across comparable flows.

**DELIVERABLE:** Heuristic-mapped findings (heuristic → issue → `file:line`/component → severity → fix) and interactions needing a running prototype to judge.

---

## 20. Content, Language & Localization (i18n)

**ROLE:** Content designer & internationalization (i18n) engineer.

**STANDARDS:** project **STYLE/CONTENT GUIDE** (§0), plain-language principles, Unicode/CLDR, ICU MessageFormat.

**OBJECTIVE:** Assess clarity, tone, and translation-readiness of all user-facing text.

**IN SCOPE**
- **Voice & tone:** adherence to the brand/style guide; consistent terminology (e.g., "Sign in" vs "Log in" used uniformly).
- **Plain language:** reading level appropriate to audience, no unexplained jargon, clear CTAs, consistent sentence/title case.
- **Microcopy quality:** button labels, empty states, error/success messages — actionable and human (coordinate wording-vs-presence with §6).
- **Inclusive language:** no biased, ableist, or exclusionary terms.
- **i18n readiness:** hardcoded user-facing strings vs externalized keys; string concatenation that breaks translation; ICU pluralization/gender.
- **Locale formatting:** dates, numbers, currency, time zones via `Intl`/CLDR, not hardcoded.
- **RTL support**, text-expansion tolerance (UI handles +30–40% length), UTF-8 encoding, locale routing/detection and fallback (per **SUPPORTED LOCALES**, §0).

**OUT OF SCOPE (do NOT do)**
- No content translation or final marketing copy.
- No SEO `hreflang` structure (§17) — cross-reference.

**ACCEPTANCE CRITERIA**
- ✅ No hardcoded user-facing strings (all via i18n keys) where localization is targeted.
- ✅ Dates/numbers/currency formatted via locale-aware APIs.
- ✅ Terminology and tone consistent with the style guide.
- ✅ Layout tolerates RTL and text expansion.

**DELIVERABLE:** Two grouped lists — (a) content/language issues (guideline → issue → `file:line` → fix), (b) i18n-readiness issues — plus an overall localization-readiness rating.

---

## 21. Information Architecture & Cognitive Load (HCI)

**ROLE:** Information-architecture specialist.

**STANDARDS:** IA best practices, progressive-disclosure and cognitive-load theory.

**OBJECTIVE:** Assess whether structure, navigation, and content hierarchy keep cognitive load low.

**IN SCOPE**
- Navigation clarity: route structure, menu organization, breadcrumbs/wayfinding, depth of nesting.
- Content hierarchy: semantic prioritization, progressive disclosure of complexity.
- Sensible defaults, pre-filled values, reduced decision points (onboarding, forms, checkout-style flows).
- Discoverability of key actions; avoidance of dead ends.

**OUT OF SCOPE (do NOT do)**
- No per-component usability heuristics (§19) or visual styling (§18).
- No navigation redesign — flag IA problems and propose structural options.

**ACCEPTANCE CRITERIA**
- ✅ Primary actions reachable within a shallow, discoverable path.
- ✅ No dead-end states without a forward/back path.
- ✅ Complex flows use sensible defaults and progressive disclosure.

**DELIVERABLE:** IA findings (issue → routing/layout `file:line` → severity → recommendation), noting what needs user-flow data to confirm.

---

# Part F — Engineering Quality

## 22. Code Quality, Testing & Maintainability

**ROLE:** Staff engineer doing a maintainability and test-strategy review.

**STANDARDS:** SOLID / clean-architecture principles, testing pyramid & testing trophy, cyclomatic-complexity & maintainability metrics, SOC 2 CC8 (change management).

**OBJECTIVE:** Assess long-term health: architecture, readability, testing, and tech debt.

**IN SCOPE**
- Architecture & separation of concerns, module boundaries, coupling/cohesion, dependency direction.
- **Test strategy:** presence and balance of unit/integration/e2e (pyramid/trophy), meaningful assertions (not just coverage %), critical-path and edge-case coverage, test flakiness/quarantine, CI gating.
- Maintainability signals: cyclomatic complexity hotspots, function/file size, duplication, dead code, inconsistent patterns, TODO/FIXME debt.
- Type safety, error-handling discipline, configuration management, dependency hygiene.

**OUT OF SCOPE (do NOT do)**
- No codebase rewrite; no duplication of security/performance sections.
- No purely stylistic preferences a linter handles — focus on maintainability impact.

**ACCEPTANCE CRITERIA**
- ✅ Critical paths covered by automated tests with meaningful assertions.
- ✅ No high-complexity functions without justification.
- ✅ Clear module boundaries with low inappropriate coupling.
- ✅ Test suite gates CI and is not chronically flaky.

**DELIVERABLE:** Prioritized maintainability findings (area → issue → severity → recommendation), a test-coverage/strategy assessment, and a tech-debt summary.

---

## 23. Documentation & Developer Experience

**ROLE:** Developer-experience / documentation engineer.

**STANDARDS:** Diátaxis documentation framework (tutorials / how-to / reference / explanation), README best practices, Architecture Decision Records (ADRs).

**OBJECTIVE:** Assess whether a new engineer (or future maintainer) can understand, run, and safely change the system.

**IN SCOPE**
- README: purpose, prerequisites, setup, run, test, deploy — does a fresh clone actually start?
- Onboarding friction: env var documentation (`.env.example`), seed data, local-dev parity.
- Architecture docs / ADRs explaining non-obvious decisions; diagrams current vs code.
- Code-level docs: public API/function docs, complex-logic comments (why, not what), inline TODOs tracked.
- API docs (OpenAPI/GraphQL) presence and sync (cross-reference §10); changelog/runbooks for ops.
- Contribution guide, code ownership, PR/issue templates.

**OUT OF SCOPE (do NOT do)**
- Do not rewrite the docs — identify gaps and inaccuracies.
- No code-maintainability deep-dive (§22) — cross-reference.

**ACCEPTANCE CRITERIA**
- ✅ A new dev can set up and run the app from the README alone.
- ✅ All required env vars documented; `.env.example` present and current.
- ✅ Non-obvious architectural decisions are recorded.
- ✅ Docs/diagrams match the current code (no stale instructions).

**DELIVERABLE:** Documentation/DX findings (gap → location → severity → recommendation) and an onboarding-readiness rating.

---

## Final Consolidated Report (run after all sections)

**ROLE:** Lead auditor consolidating all section reports for executive and engineering leadership.

**Produce:**
1. **Executive summary** (≤1 page): overall product health, risk posture, audit-readiness against each **COMPLIANCE TARGET** (§0), and the **top 5–10 cross-cutting priorities**.
2. **Health scorecard:** each of the 23 sections rated Pass / Pass-with-issues / Fail, with finding counts by severity.
3. **Risk heat map:** Section × Severity matrix (count per cell).
4. **Master findings table:** `ID | Section | Finding | Severity | CVSS/Control | File:line | Owner | Effort | Recommendation`.
5. **Compliance readiness rollup:** per framework (SOC 2 / GDPR / PCI-DSS / ISO 27001 / WCAG 2.2 / EAA) — Ready / Gaps / Not assessed.
6. **Prioritized remediation roadmap:** quick wins (low effort / high impact) vs strategic efforts, sequenced; call out any **release-blockers**.
7. **Coverage gaps:** everything not assessable from code alone — needing a live environment, runtime profiling, manual/AT testing, real-device testing, billing data, or legal review.

> **Boundary reminder:** Throughout, **report and recommend** — do not change code or touch live systems unless the human explicitly approves a proposed patch. Every claim must be evidence-backed (`file:line`) and, where one exists, control-mapped.

---

### Standards quick-reference (versions current as of mid-2026)

| Domain | Primary standard(s) |
|---|---|
| App security | OWASP Top 10:2025 · OWASP ASVS 5.0 · CWE Top 25 · CVSS v4.0 |
| API security | OWASP API Security Top 10:2023 |
| Identity | NIST SP 800-63B-4 · OAuth 2.1 · OIDC · FIDO2/WebAuthn (passkeys) |
| Supply chain | SLSA v1.0 · SBOM (SPDX/CycloneDX) · Sigstore · CIS Benchmarks |
| Privacy | GDPR · CCPA/CPRA · ISO 27701 |
| Compliance | SOC 2 TSC · ISO 27001:2022 · PCI-DSS v4.0.1 · HIPAA |
| Reliability | Google SRE (SLO/SLI/error budgets) · OpenTelemetry |
| Delivery | DORA metrics · trunk-based dev |
| Cloud | AWS/Azure/GCP Well-Architected |
| Performance | Core Web Vitals (LCP ≤2.5s · INP ≤200ms · CLS ≤0.1 @ p75) · Lighthouse |
| Accessibility | WCAG 2.2 AA · ARIA APG · EN 301 549 · EAA (2025) |
| UI tokens | W3C Design Tokens |
| Content/i18n | Plain language · Unicode CLDR · ICU MessageFormat |
| Code quality | SOLID · testing pyramid/trophy |
| Docs | Diátaxis · ADRs |
