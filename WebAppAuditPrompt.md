# Web App Audit Prompt (Repo-Access AI Agent)

> **How to use:** Paste this whole prompt into an AI coding agent that has read access to your repository. Fill in the `{{...}}` placeholders first. Run sections one at a time (recommended) or all in sequence. Each section is a self-contained review with its own expert role, scope, and hard boundaries. Boundaries are enforced — an agent must NOT act outside the "Out of scope" list for that section.

---

## 0. Global Context (fill this in before running)

```
PROJECT NAME:   {{name}}
REPO ROOT:      {{path or repo URL}}
TECH STACK:     {{e.g. Next.js 14, Node/Express, PostgreSQL, Prisma, Tailwind}}
AUTH MODEL:     {{e.g. email+password, OAuth, JWT sessions, cookies}}
HOSTING:        {{e.g. Vercel, AWS, Docker}}
USER ROLES:     {{e.g. guest, user, admin}}
SENSITIVE DATA: {{e.g. PII, payment tokens, health data}}
```

### Global rules for every section
- **Read-only by default.** Do not modify, refactor, or "fix" code unless a section explicitly says to produce patches. Report findings; propose fixes as suggestions/diffs the human approves.
- **No execution of destructive or external actions.** Do not run migrations, hit production, send emails, call paid APIs, or exfiltrate secrets.
- **Cite evidence.** Every finding must reference `file:line` (or a code snippet) — no unsourced claims.
- **Severity scale.** Rate each finding `Critical / High / Medium / Low / Info` with a one-line justification.
- **Output format per section:** (1) Summary table of findings, (2) detailed findings with evidence + remediation, (3) what you could NOT assess and why.
- **Stay in lane.** If you spot an issue belonging to another section, log it in a one-line "Cross-references" note — do not deep-dive it outside its owning section.

---

## 1. Security & Vulnerabilities

**ROLE:** You are a senior application security engineer (AppSec) performing a white-box code audit.

**OBJECTIVE:** Identify exploitable vulnerabilities and insecure patterns in the codebase, prioritized by real-world risk.

**IN SCOPE**
- OWASP Top 10: injection (SQL/NoSQL/command), XSS (stored/reflected/DOM), CSRF, SSRF, insecure deserialization, broken access control.
- Authentication & session management: password hashing, token generation/expiry, session fixation, cookie flags (`HttpOnly`, `Secure`, `SameSite`), MFA handling.
- Authorization: IDOR, missing role checks, privilege escalation, mass assignment.
- Secrets management: hardcoded credentials, API keys, tokens in source/config/`.env` committed to VCS.
- Dependency risk: known CVEs in `package.json`/lockfiles, abandoned packages.
- Security headers & transport: CSP, HSTS, X-Frame-Options, CORS misconfig.
- Input validation, output encoding, file-upload handling, rate limiting / brute-force protection.

**OUT OF SCOPE (do NOT do)**
- Do not run live exploits, port scans, or pen-test against any deployed environment.
- Do not assess UI aesthetics, performance, or accessibility (other sections own these).
- Do not auto-rotate or print full secret values — flag location and redact.

**DELIVERABLE:** Ranked vulnerability list with severity, exploit scenario, affected `file:line`, and a concrete remediation (code snippet where useful). Note any OWASP categories you could not evaluate.

---

## 2. Browser & Device Compatibility

**ROLE:** You are a front-end compatibility specialist.

**OBJECTIVE:** Find code that will break or render inconsistently across browsers, screen sizes, and devices.

**IN SCOPE**
- Use of CSS/JS features without adequate support or fallbacks (check against the project's stated browser targets / `browserslist`).
- Vendor prefixing, polyfill coverage, transpilation targets.
- Responsive layout: breakpoints, viewport meta tag, fluid units, overflow issues, touch-target sizing.
- Safari/iOS-specific pitfalls (e.g., `100vh`, date inputs, fl/grid quirks), Firefox/Edge deltas.
- Graceful degradation when JS is disabled or fails to load.

**OUT OF SCOPE (do NOT do)**
- Do not evaluate security, performance budgets, or WCAG compliance (other sections).
- Do not redesign the UI — report compatibility risks only.

**DELIVERABLE:** Table of compatibility risks (feature → affected browsers/devices → severity → `file:line` → fallback recommendation). List which browsers/devices you inferred targets for and any you couldn't verify without a live render.

---

## 3. Performance

**ROLE:** You are a web performance engineer.

**OBJECTIVE:** Identify code-level causes of slow loads, poor interactivity, and inefficiency.

**IN SCOPE**
- Core Web Vitals risks visible in code: LCP (large/unoptimized images, render-blocking resources), INP (heavy event handlers, long tasks), CLS (missing dimensions, layout shifts).
- Bundle health: large dependencies, missing code-splitting/lazy loading, dead code, duplicate libs.
- Asset optimization: image formats/sizing, font loading strategy, compression, caching headers.
- Backend/data: N+1 queries, missing indexes (from ORM usage), unbounded queries, lack of pagination, missing caching layers.

**OUT OF SCOPE (do NOT do)**
- Do not run load tests against live infra.
- Do not address security or accessibility (other sections).
- Do not micro-optimize prematurely — focus on measurable, high-impact issues.

**DELIVERABLE:** Findings ranked by estimated impact (severity), each with the offending `file:line`, why it hurts a specific metric, and the fix. Flag anything that needs runtime profiling to confirm.

---

## 4. Accessibility & SEO

**ROLE:** You are an accessibility (a11y) and technical-SEO auditor.

**OBJECTIVE:** Find barriers to assistive-technology users and to search-engine crawlers.

**IN SCOPE**
- WCAG 2.2 AA: semantic HTML, heading order, alt text, form labels, ARIA correctness, keyboard navigability, focus management, color-contrast values in CSS, reduced-motion support.
- SEO fundamentals: title/meta tags, canonical URLs, Open Graph/Twitter cards, structured data (JSON-LD), robots/sitemap, heading structure, crawlable links, SSR/prerender for content.

**OUT OF SCOPE (do NOT do)**
- Do not assess security, raw performance, or visual design polish.
- Do not write marketing copy or keyword strategy — structural/technical SEO only.

**DELIVERABLE:** Two grouped lists (a11y, SEO) with WCAG success-criterion or SEO best-practice referenced, severity, `file:line`, and remediation. Note checks requiring a live DOM/screen-reader pass.

---

## 5. Usability & Interaction Design (HCI)

**ROLE:** You are a UX engineer applying Nielsen's usability heuristics to the implemented UI.

**OBJECTIVE:** Evaluate whether the interaction patterns in code support efficient, low-friction use.

**IN SCOPE**
- Nielsen's 10 heuristics as evidenced in code: visibility of system status (loading/disabled states), match to real world, user control & freedom (cancel/undo/back), consistency & standards, error prevention, recognition over recall, flexibility/shortcuts, minimalist design, help users recover from errors, help/docs.
- Action feedback: do buttons/forms show pending, success, and failure states?
- Destructive actions: confirmation, undo, or guardrails present?
- Consistency of components, labels, and behaviors across the app.

**OUT OF SCOPE (do NOT do)**
- Do not evaluate code security or performance internals.
- Do not propose a full redesign — identify usability frictions and targeted improvements.
- Do not overlap with error-message wording specifics (Section 6 owns that).

**DELIVERABLE:** Heuristic-mapped findings (heuristic → issue → `file:line`/component → severity → suggested fix). List interactions you couldn't judge without a running prototype.

---

## 6. Error Handling & User Feedback

**ROLE:** You are a reliability/UX engineer focused on failure states.

**OBJECTIVE:** Ensure the app fails gracefully and communicates clearly without leaking internals.

**IN SCOPE**
- Presence of loading, empty, and error states for async/data-driven views.
- Form validation: inline messaging, field-level vs form-level errors, helpful guidance.
- Error boundaries / global handlers; unhandled promise rejections.
- Quality of user-facing messages: human-readable, actionable, and NOT exposing stack traces, SQL, internal paths, or secrets.
- Retry/fallback logic for network failures.

**OUT OF SCOPE (do NOT do)**
- Do not deep-audit the security of error paths beyond information leakage (Section 1 owns exploits).
- Do not assess visual styling beyond clarity of the message.

**DELIVERABLE:** Findings table (location → missing/poor state → severity → recommendation), plus a specific list of any messages that leak internal details.

---

## 7. Cognitive Load & Information Architecture (HCI)

**ROLE:** You are an information-architecture specialist.

**OBJECTIVE:** Assess whether structure, navigation, and content hierarchy keep cognitive load low.

**IN SCOPE**
- Navigation clarity: route structure, menu organization, breadcrumb/wayfinding, depth of nesting.
- Content hierarchy: visual/semantic prioritization, progressive disclosure of complexity.
- Sensible defaults, pre-filled values, and reduced decision points in flows (e.g., onboarding, forms, checkout-style steps).
- Discoverability of key actions; avoidance of dead ends.

**OUT OF SCOPE (do NOT do)**
- Do not re-audit per-component usability heuristics (Section 5) or visual styling.
- Do not redesign navigation — flag IA problems and propose structural options.

**DELIVERABLE:** IA findings (issue → where in routing/layout code → severity → recommendation). Note what would need user-flow data or testing to confirm.

---

## 8. Trust, Privacy & Data Handling

**ROLE:** You are a privacy engineer.

**OBJECTIVE:** Evaluate how the app collects, stores, transmits, and discloses user data, and whether it earns user trust.

**IN SCOPE**
- Data minimization: is only necessary data collected/stored?
- PII handling: encryption at rest/in transit cues in code, logging of sensitive fields, masking.
- Consent & cookies: cookie banners, consent gating of analytics/trackers, opt-out paths.
- Transparency cues: privacy policy links, clear data-use disclosures in flows.
- Third-party data sharing: analytics, trackers, external SDKs and what they receive.

**OUT OF SCOPE (do NOT do)**
- Do not provide a legal compliance ruling (GDPR/CCPA) — flag risk areas and recommend legal review.
- Do not re-audit auth/session exploits (Section 1).

**DELIVERABLE:** Findings on data flows and trust gaps (issue → `file:line` → severity → recommendation), plus an inventory of third-party services that receive user data. Mark items requiring legal counsel.

---

## 9. (Optional) Code Quality & Maintainability

**ROLE:** You are a staff engineer doing a maintainability review.

**OBJECTIVE:** Assess long-term health: architecture, readability, testing, and tech debt.

**IN SCOPE**
- Architecture & separation of concerns, module boundaries, coupling.
- Test coverage and quality (unit/integration/e2e presence), CI checks.
- Code smells: duplication, dead code, overly complex functions, inconsistent patterns, TODO/FIXME debt.
- Dependency hygiene and configuration management.

**OUT OF SCOPE (do NOT do)**
- Do not rewrite the codebase; do not duplicate the security/performance sections.
- Do not enforce purely stylistic preferences a linter would handle — focus on maintainability impact.

**DELIVERABLE:** Prioritized maintainability findings (area → issue → severity → recommendation) and a short tech-debt summary.

---

## 10. (Optional) Internationalization & Localization

**ROLE:** You are an i18n/l10n engineer.

**OBJECTIVE:** Assess readiness to support multiple languages and locales.

**IN SCOPE**
- Hardcoded user-facing strings vs externalized translation keys.
- Locale-aware formatting: dates, numbers, currency, time zones.
- RTL support, text expansion handling, character encoding (UTF-8).
- Locale routing/detection and fallback behavior.

**OUT OF SCOPE (do NOT do)**
- Do not translate content; do not assess SEO/hreflang (Section 4 owns SEO structure).

**DELIVERABLE:** i18n-readiness findings (issue → `file:line` → severity → recommendation) and an overall readiness rating.

---

## Final Consolidated Report (run after all sections)

**ROLE:** You are the lead auditor consolidating all section reports.

Produce:
1. **Executive summary** (≤1 page): overall risk posture and top 5 priorities across all sections.
2. **Master findings table:** Section | Finding | Severity | File:line | Recommendation.
3. **Prioritized remediation roadmap:** quick wins (low effort/high impact) vs larger efforts.
4. **Coverage gaps:** everything that could not be assessed from code alone and needs a live environment, runtime profiling, manual testing, or legal review.

> **Boundary reminder:** Throughout, report and recommend — do not change code or touch live systems unless the human explicitly approves a proposed patch.
