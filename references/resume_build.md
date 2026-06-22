# Resume Build Instructions

## Standard Package

Every Build produces three files:
1. **ATS-optimized resume** (.docx) — plain formatting, keyword-dense, no tables
2. **Recruiter-branded resume** (.docx) — branded header, impact metrics table, value proposition paragraph
3. **Cover letter** (.docx) — company-specific, voice-matched, 3–4 paragraphs

---

## ATS Resume Specs

**Formatting:**
- Standard section headers: Summary, Experience, Education, Skills, Certifications
- Consistent date format: Mon YYYY – Mon YYYY (or Present)
- No graphics, columns, tables, text boxes, or headers/footers with critical info
- Font: standard (Calibri, Arial, Times New Roman)
- 1–2 pages depending on career length and role seniority
- Margins: 0.75"–1"

**Content rules:**
- Every bullet starts with an action verb (past tense for prior roles, present for current)
- Every bullet has a metric or outcome where possible
- Keywords pulled directly from the JD — match phrasing, not just concepts
- Avoid jargon the ATS won't recognize — use the exact phrase from the posting

**Summary / Headline:**
- 2–3 sentences max
- Lead with positioning statement, not job title
- Include 3–5 high-signal keywords from the JD

---

## Recruiter Resume Specs

Everything in ATS version, plus:

**Branded header:**
- Name (large), title/positioning line, contact info, LinkedIn, portfolio
- One-sentence brand statement under the header

**Impact metrics table (after header, before experience):**
- 4–6 cells: key metrics the recruiter should remember
- Example: `854% eCommerce revenue growth | 9 years founder-direct | 14 years ops`

**Value proposition paragraph:**
- 3–4 sentences expanding on the summary
- Addresses the company's likely problem (diagnosed from JD)
- Written in user's voice — no corporate filler

---

## Build Workflow (Node.js / docx library)

```bash
# Install
npm install docx

# Validate output
python /mnt/skills/public/docx/scripts/office/validate.py [output_file.docx]

# Output to
/mnt/user-data/outputs/
```

**File naming convention:**
```
[Company]_[RoleShortTitle]_[LastName]_ATS.docx
[Company]_[RoleShortTitle]_[LastName]_Recruiter.docx
[Company]_[RoleShortTitle]_[LastName]_CoverLetter.docx
```

---

## Voice Rules for Resumes

**Do:**
- Lead bullets with strong verbs: Built, Designed, Launched, Scaled, Negotiated, Reduced, Grew
- Use the exact metric: "854% revenue growth" not "significant revenue growth"
- Name the scope: "team of 4 across 2 direct reports" not "small team"
- Name the tool when it adds credibility: "Odoo ERP," "Salesforce," not just "CRM system"

**Never:**
- Em dashes — use en dashes ( – ) or pipes ( | ) instead
- "Excited to," "passionate about," "dynamic," "results-driven"
- Exclamation points
- First person ("I built" → "Built")
- Passive voice where active is available ("Was responsible for" → "Owned")
- Vague verbs: "helped," "assisted," "supported," "worked on"

---

## Keyword Strategy

After parsing the JD, build a keyword list in three tiers:

| Tier | Description | Treatment |
|---|---|---|
| Tier 1 | Exact-match must-haves from JD | Use verbatim in bullets and summary |
| Tier 2 | Implied skills from responsibilities | Rephrase bullets to include them |
| Tier 3 | Nice-to-haves and culture signals | Weave into cover letter and recruiter version |

---

## Gap Bridging

When the user has a gap vs. the JD:
- Name the gap explicitly in the cover letter; don't hide it
- Find the closest analog experience and draw the bridge
- If gap is a hard disqualifier (e.g., required credential not held), flag before building
