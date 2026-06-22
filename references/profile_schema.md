# Master Career Profile — Schema & Achievement Bank

## Purpose

Maintain a structured, running profile extracted from resumes, documents, and
conversational context. This profile powers all application materials, scoring, and
strategy decisions within a session.

---

## Profile Schema

### 1. Identity & Contact
- Full name
- Location (city, state)
- Email, LinkedIn URL, Portfolio URL
- Work authorization (countries/regions)

### 2. Positioning
- Brand statement (1–2 sentences, in user's voice)
- Target roles (list of titles)
- Target industries / company types
- Comp floor and stated range for applications
- Location preference (on-site / hybrid / remote; willing to relocate?)

### 3. Core Competencies
Group into clusters, e.g.:
- Operations & Systems
- Team Leadership & Development
- Cross-functional Strategy
- Financial / P&L
- Technology & Tools

### 4. Tech Stack
Organize by category:
- CRM / ERP
- eCommerce / Marketplace
- Analytics / BI
- Project / Ops Management
- AI / Automation
- Other

### 5. Work History
For each role:
```
Company: [Name]
Title: [Title]
Dates: [Month Year – Month Year or Present]
Reporting to: [Title of manager]
Team scope: [Direct reports, indirect reports]
Summary: [2–3 sentences on scope and mandate]
Key achievements:
- [Metric-anchored bullet]
- [Metric-anchored bullet]
```

### 6. Education
- Degree, Institution, Year (if held)
- Certifications (name, issuer, year or "in progress")
- Continuing education, bootcamps, executive programs

### 7. Recognition & Visibility
- Awards and named honors
- Press mentions, publications, editorial credits
- Speaking engagements, panels, presentations
- Civic appointments, advisory roles, steering committees

### 8. Portfolio & Links
- Portfolio URL
- LinkedIn URL
- GitHub, Notion, or other public work samples

---

## Achievement Bank

Store reusable STAR stories and quantified wins. Each entry:

```
### [Achievement Title]
**Situation:** [Context — what was broken, missing, or at risk]
**Task:** [What you were responsible for]
**Action:** [What you actually did — specific, named steps]
**Result:** [Quantified outcome — revenue, time, %, headcount, cost]
**Tags:** [Keywords: crisis, eCommerce, team, systems, growth, pivot, etc.]
**Usable for:** [Types of roles or interview questions this serves]
```

---

## Profile Snapshot (offer after every build or update)

When the profile is built or updated, generate a plain-text Profile Snapshot the user
can copy to a new chat:

```
## Profile Snapshot — [Name] — [Date]

**Positioning:** [Brand statement]
**Target roles:** [List]
**Comp floor:** [Amount]
**Location:** [Preference]

**Work history (summary):**
[Company | Title | Dates — 1-line scope]
[...]

**Key achievements:**
- [Top 5–7 metric-anchored bullets]

**Tech stack:** [Comma-separated list]

**Education / Certs:** [List]

**Portfolio:** [URL]
**LinkedIn:** [URL]
```

---

## Extraction Rules

When extracting from uploaded documents:
- Pull exact titles, dates, and companies — never infer or round
- Preserve quantified metrics exactly as stated
- Flag any discrepancy between documents (e.g., different dates for same role)
- Ask only when something critical is missing — do not ask about nice-to-haves
- Never fabricate achievements, metrics, credentials, or employers
