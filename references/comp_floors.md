# Compensation Floors & Benchmarks

## Purpose

Reference for evaluating whether a role's compensation clears the user's floor.
Used in scoring deductions and offer evaluation.

---

## How to Use

1. Identify role type and location from the JD
2. Find the applicable floor below
3. Compare to the JD's stated range or estimated market rate
4. Apply the -0.5 deduction if comp ceiling is within 10% of floor
5. Apply the -1.0 location deduction if comp is tight AND location is a mismatch
6. Auto-archive only if comp ceiling is clearly below floor (not just close)

---

## Floor Reference Table

*These are starting defaults. Update to reflect the user's actual stated preferences.*

| Role Type | Market | Floor | Typical Range |
|---|---|---|---|
| Director / Head of Ops | Dallas (local) | $110K | $120K–$150K |
| Director / Head of Ops | Remote | $125K | $135K–$165K |
| VP of Operations | Major city (relocation) | $145K | $150K–$185K |
| Chief of Staff | Any market | $105K | $115K–$155K |
| BizOps Lead / Strategy & Ops | Remote | $120K | $130K–$160K |

**Stated range in applications:** $140K–$160K (use as the anchoring ask)

**Major city relocation threshold:** requires salary >$160K to clear floor net of cost of living

---

## Comp Deduction Logic

```
Comp ceiling = highest number in stated range (or midpoint if only one number given)

If comp ceiling < user's floor → AUTO-ARCHIVE
If comp ceiling is within 10% above user's floor → -0.5 deduction
If comp ceiling is comfortably above floor → no deduction
```

**Example:**
- User floor: $110K (Dallas Director)
- Role range: $115K–$130K → ceiling $130K → 18% above floor → no deduction
- Role range: $105K–$120K → ceiling $120K → 9% above floor → -0.5 deduction
- Role range: $90K–$108K → ceiling $108K → below $110K floor → ARCHIVE

---

## Location Modifier

The location deduction (-1.0) fires ONLY when both conditions are true:
- Location is a mismatch (role requires relocation or specific geography user isn't in)
- Comp ceiling is at or below floor

If comp is strong (well above floor), location mismatch is scored as a soft consideration
only — no numeric deduction.

---

## Equity & Total Comp

When a role includes equity:
- Do not add equity to base for floor comparison purposes
- Note equity separately in the pipeline log
- At offer stage, model expected value under different scenarios (acquisition, IPO, flat)
- For early-stage companies: use conservative assumptions (50% haircut on stated value)

---

## Benchmarking Sources

When market rates need verification, check:
- LinkedIn Salary (role + location specific)
- Glassdoor (comp reports for named companies)
- Levels.fyi (for tech-adjacent roles)
- Payscale (ops leadership benchmarks)

Always flag whether a figure is estimated vs. sourced from a named benchmark.
