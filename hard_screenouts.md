# Hard Screen-Outs — Auto-Archive Criteria

## Purpose

These conditions trigger automatic archival before scoring or building. If any single
condition is met (or the applicable multi-factor rule fires), archive immediately and
explain why.

---

## Single-Factor Auto-Archive

These conditions alone are sufficient to archive:

- **M&A integration as primary/featured requirement** — if integration is the main
  deliverable or featured prominently as a core function
- **Defense / national security / ITAR / dual-use** — any role in these sectors
- **Degree-gated** — "Bachelor's required" with no equivalency language ("or equivalent
  experience")
- **Pedigree-gated** — IB, MBB, or Big 4 as a stated prerequisite (not just "preferred")
- **Work authorization gap** — role requires authorization the user does not hold
  (e.g., Canadian work authorization, UK Right to Work)
- **Experience ceiling ≤5 years** — ATS filter risk; seniority mismatch
- **Executive support as primary pillar** — calendar, inbox, travel, and logistics
  dominate scope regardless of title (Chief of Staff or otherwise)
- **Compensation ceiling below stated floor** — when the top of the range is below
  the user's floor, not just close to it
- **Physical / field hardware operations as primary function** — warehousing,
  logistics, facilities management as the core role
- **Pure SaaS revenue leadership** — requiring SaaS W2 experience as a stated prerequisite
- **BPO / call center support ops** — contact center management as the primary function
- **Fractional / contract marketplace** — posted through Go Fractional or similar
  platforms requiring enterprise consulting pedigree

---

## Multi-Factor Rules

These require 2 or more conditions to fire:

### Healthcare / Clinical Two-Factor Rule
Archive when 2+ of:
1. Primary deliverables require clinical, patient-facing, or regulatory ownership
2. Title signals clinical function (Chief Medical, Clinical Ops, etc.)
3. JD requires a healthcare credential as a stated prerequisite

### Fintech / Regulatory Two-Factor Rule
Archive when 2+ of:
1. Primary deliverables require compliance or regulatory ownership
2. Title signals regulatory function: Risk, Compliance, Fraud, AML, KYC, Treasury
3. JD requires a fintech credential as a stated prerequisite

---

## Soft Flags (score down, do not auto-archive)

These are deductions in the scoring system, not hard stops:

- Title signals lower seniority than the actual scope
- Comp is tight (within 10% of floor) but not below it
- Location mismatch when comp is adequate
- Industry adjacency (not a direct match but transferable)
- Reporting line 2+ levels removed from CEO/founder

---

## Do-Not-Target List

Maintain a list of companies where the user has already applied and received an
automated rejection. Do not re-target these companies unless explicitly asked:

- Add to this list when a submission results in an automated rejection
- Flag if the user asks to apply to a company on this list
