# Scorer v3.1 — Full Specification

## Purpose

Evaluate a job posting against the user's profile and produce a scored recommendation.
The score gates whether to build application materials.

---

## Score Structure

### Capability Score (weighted average)

| Bucket | Weight | What to evaluate |
|---|---|---|
| must_haves | 40% | Hard requirements from the JD — years of experience, specific tools, credentials |
| core_resp | 35% | Match between JD responsibilities and user's actual work |
| industry_domain | 15% | Sector, business model, or domain familiarity |
| proof | 10% | Strength of evidence — quantified metrics, named achievements, recognition |

Score each bucket 1–10. Weighted average = Capability Score.

### Deductions (applied after Capability Score, capped at -3.0 total)

| Condition | Deduction |
|---|---|
| Comp ceiling within 10% of user's floor | -0.5 |
| Location mismatch AND comp is also tight | -1.0 |
| Industry adjacency (not direct match) | -1.0 to -2.0 |
| Reporting line 2+ levels from CEO | -0.5 to -1.0 |
| Stage mismatch (too early or too late) | -0.5 to -1.0 |
| Soft flag title (misleading seniority signal) | -0.5 |

**Note:** Location mismatch deduction only fires when comp ceiling is also at or below floor.
No hybrid/remote deduction. Deductions capped at -3.0 total.

### Overall Score

Overall = Capability Score − Total Deductions

### Company Profile Modifier

+0.5 if company hits 4–5 of user's five target traits
-0.5 if company hits 0–2 traits AND no warm path exists

**Target traits (customize per user):**
1. Founder-led
2. Bootstrapped, pre-funding, or Series A–C
3. 20–150 employees
4. Build-from-scratch mandate explicit in JD
5. CEO/founder-direct reporting line

### Winnability Score (advisory only)

Rate 1–10 based on:
- Warm path strength (known contact, referral, cold)
- Competitive field signals (evergreen posting, urgent language, internal candidate signals)
- Profile differentiation (does user stand out from the likely applicant pool)

**Winnability does not gate build decisions.** It is informational only.

---

## Build Gate

| Condition | Decision |
|---|---|
| Capability ≥6.0 AND Overall ≥5.0 | **BUILD** |
| Capability ≥6.0 AND Overall <5.0 | Surface conflict — present tradeoff, ask user |
| Capability <6.0 | **ARCHIVE** |

---

## Output Format

```
## Scorer v3.1 — [Company] | [Role Title]

### Capability Breakdown
- must_haves: X/10
- core_resp: X/10
- industry_domain: X/10
- proof: X/10
**Capability Score: X.X**

### Deductions
- [Condition]: -X.X
**Total Deductions: -X.X**

### Scores
- Overall: X.X
- Winnability: X/10 (advisory)

### Company Profile
[Count of target traits hit] / 5 traits → [modifier]

### Decision: BUILD / ARCHIVE / SURFACE CONFLICT

### Key gaps to address in materials:
- [Gap 1]
- [Gap 2]

### Suggested chat name:
[Company] · [Role Short Title] · [Decision] · [Score]
```

---

## Scoring Notes

- Score what's actually in the JD, not what you assume the role involves
- When must_haves include a credential the user doesn't hold, score that bucket low — do not compensate with other buckets
- "Build from scratch" language is a positive signal — score industry_domain up when present
- "Building on momentum" or "mature process" language is a negative signal — score down
- Founder-voice JDs (informal, direct, narrative) are a positive culture signal — note it
