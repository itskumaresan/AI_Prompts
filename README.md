# AI_Prompts

Reusable, production-grade prompts for AI coding agents and assistants.

## Prompts

### [WebAppAuditPrompt.md](./WebAppAuditPrompt.md) — The Complete Web Application Audit

A one-stop audit harness for an AI agent with **read access to your repository**. It assigns a distinct expert **role** to each engineering domain, anchors every domain to current named **standards** (OWASP Top 10:2025, ASVS 5.0, WCAG 2.2, SOC 2, GDPR, PCI-DSS v4.0.1, NIST 800-63B-4, ISO 27001:2022, SLSA, DORA, Core Web Vitals, and more), and enforces **measurable acceptance criteria** with `file:line` evidence.

**23 expert roles across 6 parts:**

| Part | Sections |
|------|----------|
| **A — Security, Privacy & Trust** | App Security · Identity/Auth · DevSecOps & Supply Chain · Privacy (GDPR/CCPA) · Compliance (SOC 2/ISO 27001/PCI/HIPAA) |
| **B — Reliability & Operations** | SRE/Observability · CI/CD (DORA) · Cloud Architecture · FinOps |
| **C — Data & Interfaces** | API Design · Database/Data Layer |
| **D — Performance & Frontend** | Core Web Vitals · Browser Compatibility · Mobile/Responsive · Sustainability |
| **E — Human Experience** | Accessibility (WCAG 2.2) · SEO · UI/Design System · UX · Content/i18n · Information Architecture |
| **F — Engineering Quality** | Code Quality/Testing · Documentation/DX |

Plus a **Final Consolidated Report** that rolls everything up for leadership (health scorecard, risk heat map, compliance readiness, remediation roadmap).

**How to use:**
1. Paste the prompt into an AI coding agent that has read access to your repo.
2. Fill in every `{{...}}` placeholder in **Section 0** (project context, tech stack, compliance targets, etc.) — accuracy depends on it.
3. Run it **one section at a time** (recommended for depth), a **whole Part** for a themed sweep, or **all 23** for a full audit.
4. Finish with the **Final Consolidated Report** to roll findings up.

**Guarantees baked in:** read-only by default, hard out-of-scope boundaries per section, `file:line` evidence for every claim, standardized severity + CVSS + control mapping, and ✅/⚠️/❌/❓ acceptance-criteria checklists.
