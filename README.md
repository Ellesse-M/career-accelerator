# Career Accelerator Skill

A Claude skill for active job seekers targeting operations, strategy, Chief of Staff,
and leadership roles at growth-stage companies. Combines resume strategy, ATS optimization,
voice-matched writing, and pipeline management into a single deployable skill.

---

## What This Skill Does

**Craft layer:**
- Scores job postings against your profile (Scorer v3.1)
- Builds ATS-optimized and recruiter-branded resumes
- Writes cover letters in your voice
- Answers application screening questions

**Strategy layer:**
- Maintains a running pipeline log with status tracking
- Advises on targeting, warm path strategy, and company fit
- Provides market intelligence on role types, comp benchmarks, and ATS behavior
- Supports interview prep, offer evaluation, and outreach messaging

---

## Quick Start

1. **Set up your profile.** Paste your resume into the chat or upload it. The skill
   extracts your work history, achievements, tech stack, and preferences automatically.

2. **Score a role.** Paste a job posting and type `Score`. The skill runs a full
   evaluation and recommends Build, Archive, or surfaces a conflict.

3. **Build materials.** Type `Build` (or just `yes`) to generate the full package:
   ATS resume, recruiter resume, and cover letter — all as downloadable .docx files.

4. **Track it.** Type `Add to pipeline` to log the role. The skill maintains and
   regenerates a downloadable pipeline log after every session.

---

## File Structure

```
career-accelerator/
├── SKILL.md                          # Main skill instructions (start here)
└── references/
    ├── scorer_v3_1.md                # Scoring system — buckets, deductions, build gate
    ├── profile_schema.md             # Career profile and achievement bank schema
    ├── resume_build.md               # Resume build workflow and voice rules
    ├── pipeline_log_format.md        # Pipeline log schema and file management
    ├── hard_screenouts.md            # Auto-archive criteria
    └── comp_floors.md                # Compensation floor reference and benchmarking
```

---

## Customization

This skill is built as a general template. To personalize it:

**In SKILL.md:**
- Update the "Target traits" list under Company Profile Modifier to reflect your target
  company profile
- Add your single-word quick-trigger commands if you want custom shortcuts

**In `references/comp_floors.md`:**
- Replace the floor reference table with your actual comp requirements by role type and market

**In `references/hard_screenouts.md`:**
- Add companies to the Do-Not-Target list as you accumulate rejections
- Adjust the multi-factor rules if your field has different screen-out logic

**In `references/profile_schema.md`:**
- No changes needed — this populates dynamically from your uploaded resume

---

## Commands Reference

| Command | Action |
|---|---|
| `Score` | Full v3.1 evaluation of a pasted job posting |
| `Build` | Generate ATS resume + recruiter resume + cover letter |
| `Add to pipeline` | Log the current role in the pipeline |
| `Archive` | Close a role with reason |

---

## Voice Rules Summary

For users adapting this to their own voice:

The default voice is: **sharp and witty meets calm and authoritative**. Direct, warm,
practical. No exclamation points, no "excited to," no em dashes, no corporate filler.

To change the voice, edit the Voice & Style Rules section in `SKILL.md` and the
"Never" rules in `references/resume_build.md`.

---

## Pipeline Log

The pipeline log is a markdown file regenerated after every session. It tracks:
- Active roles (status, score, warm path, deadline)
- Archived roles (outcome, reason)

The skill outputs a dated file (`pipeline_log_updated_YYYY-MM-DD.md`) after every
scoring or build session. You provide the current log at the start of each session.

---

## Requirements

- Claude with file creation / computer use capabilities (for .docx output)
- Node.js + `docx` npm package (installed automatically during build)
- Python (for .docx validation via the included validation script)

---

## License

MIT — use freely, adapt to your own job search, share with others.
