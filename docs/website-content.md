
---

# 📄 FILE 2 — `website-content.md`

```md
# Personal Website Content
Backend Engineer — Content Source for AI Generation

This document provides **structured content data** to be injected into
components defined in `website-spec.md`.

The AI model MUST map this data into the correct components.

---

## 1. GLOBAL PROFILE

### Full Name
Furkan Meraloğlu

### Role / Title
Backend Engineer

### Location
Remote — based in Turkey

### Short Positioning Line
Backend engineer building reliable, data-intensive SaaS systems.

---

## 2. HERO SECTION CONTENT

### Greeting
Hi, I’m Furkan.

### Primary Statement
Backend engineer focused on correctness, reliability, and system design.

### Supporting Paragraph
I have 4+ years of experience building and maintaining production-grade B2B SaaS systems.
My work focuses on backend architecture, data integrity, payment flows, and long-lived systems
that operate under real-world constraints.

### Hero Links
- View Projects → `/projects`
- Download CV → `/cv.pdf`
- GitHub → (external link)
- LinkedIn → (external link)

---

## 3. EXPERIENCE SNAPSHOT (HOMEPAGE)

### Experience Item 1
Role: Backend Developer  
Company: Iceberg Digital  
Period: 2022 — Present  
Summary: Building high-traffic, data-intensive B2B SaaS systems with strong compliance and financial correctness requirements.

### Experience Item 2
Role: Backend Developer  
Company: Previous Company  
Period: 2020 — 2022  
Summary: Contributed to backend services, APIs, and data-driven features in production systems.

---

## 4. SELECTED PROJECTS (HOMEPAGE)

Maximum: **3 projects**

### Project 1
Name: ClearCheck  
Tagline: Compliance & payments platform for B2B SaaS  
Role: Backend Engineer  
Outcome: Unified compliance workflows, auditable payments, and reliable state management  
Stack: Laravel · PostgreSQL · Stripe · External APIs  
Case Study URL: `/projects/clearcheck`

---

## 5. HOW I WORK SECTION

Provide 3–4 short value statements.

- I prioritize data integrity and correctness over premature optimization.
- I design systems with failure, retries, and observability in mind.
- I prefer explicit state and clear contracts between system boundaries.
- I value pragmatic solutions that survive real production constraints.

---

## 6. WRITING SECTION (OPTIONAL)

If enabled, list up to 3 items.

### Writing Item 1
Title: Designing Reliable Payment Workflows  
Date: 2024  
URL: `/writing/reliable-payments`

---

## 7. PROJECT CASE STUDY — ClearCheck

### Header
Project Name: ClearCheck  
Summary: End-to-end compliance & payments platform for B2B SaaS customers

Meta:
- Role: Backend Engineer
- Period: 2022 — Present
- Stack: Laravel · PostgreSQL · Stripe · External Compliance APIs

---

### Problem & Context
Estate agencies in the UK must comply with strict AML and identity verification regulations.
Existing workflows were fragmented, manual, and difficult to audit, especially when combined
with payment flows and customer billing.

ClearCheck was built to unify compliance checks, payments, and auditability into a single
backend-owned workflow without disrupting existing production systems.

---

### Constraints & Requirements
- Financial transactions must be fully auditable
- Strong consistency between payments and compliance state
- External APIs with variable latency and failure modes
- No disruption to existing customers or data
- Company-level and branch-level configurability

---

### Architecture & Design Decisions
- Explicit modeling of compliance and payment states
- Idempotent and replay-safe Stripe integration
- Timeline-based audit trail for all critical actions
- Configuration-driven behavior instead of branching logic

---

### Implementation Highlights
- Canonical normalization of external API responses
- Strict monetary handling to avoid rounding errors
- Defensive retry and failure-handling strategies
- Database constraints enforcing correctness
- Structured logging for traceability

---

### Outcomes & Impact
- Reduced manual compliance and billing work
- Improved auditability and financial confidence
- Enabled new compliance-driven workflows
- Reliable operation under real production load

---

### Lessons Learned
- Earlier reconciliation tooling would have reduced manual checks
- Some legacy assumptions required additional defensive logic
- Certain workflow parts could be further modularized over time

---

## 8. FOOTER CONTENT

Closing Line:
Currently working remotely from Turkey.

Footer Links:
- Email
- GitHub
- LinkedIn