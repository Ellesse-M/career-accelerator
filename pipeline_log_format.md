# Pipeline Log — Format & Management

## Purpose

The pipeline log is the source of truth for all active and archived job applications.
It must be updated and regenerated as a downloadable file after every scoring session,
build, or status change.

---

## File Naming

```
pipeline_log_updated_YYYY-MM-DD.md
```

Always use today's date. Never overwrite the source file directly — copy, edit, and
output to the user's outputs directory.

---

## File Structure

```markdown
# Job Application Pipeline — [Name]
Last updated: [Date]

---

## Active pipeline

### [Company Name]
- **Role:** [Full title]
- **Status:** [Submitted | Interviewing | Offer | On hold]
- **Submitted:** [Date or "not yet"]
- **Score:** [X.X overall / X.X capability]
- **Warm path:** [Yes — [contact name] | No | Attempted]
- **Deadline:** [Date or "none"]
- **Notes:** [Any relevant context — rescheduled interview, comp pending, etc.]

---

## Archived

### [Company Name]
- **Role:** [Full title]
- **Closed:** [Date]
- **Outcome:** [Auto-rejection | Work auth required | Below comp floor | etc.]
- **Score:** [X.X if scored]
- **Notes:** [1 line of context]
```

---

## Workflow

**To update the log:**

```bash
# 1. Copy from project directory to working directory
cp /mnt/project/pipeline_log_updated_YYYY-MM-DD.md /home/claude/pipeline_working.md

# 2. Inspect before editing
grep -n "## Active pipeline" /home/claude/pipeline_working.md
view /home/claude/pipeline_working.md --view_range [start, end]

# 3. Edit via str_replace (exact string matching required)
# str_replace requires the old_str to match EXACTLY including whitespace and newlines

# 4. Copy to outputs
cp /home/claude/pipeline_working.md /mnt/user-data/outputs/pipeline_log_updated_YYYY-MM-DD.md
```

**Insertion rules:**
- New active entries: insert after `## Active pipeline` heading, before first existing role
- Archived entries: insert before the next alphabetical/chronological entry
- `str_replace` requires exact whitespace match — use `view` with line ranges before replacing

---

## Status Definitions

| Status | Meaning |
|---|---|
| Submitted | Application sent, awaiting response |
| Warm path pending | Materials built, holding for warm intro |
| Interviewing | Active interview process underway |
| Offer | Offer received, evaluating |
| On hold | Paused — deadline pending, waiting on contact, etc. |
| Closed — Rejection | Rejected at any stage |
| Closed — Withdrew | User withdrew |
| Closed — No auth | Work authorization gap caught |
| Closed — Comp | Comp ceiling below floor |
| Closed — Auto | Automated rejection with no human review signal |

---

## Pipeline Review Cadence

Suggest a weekly pipeline review when the log has 5+ active entries:
- Flag roles with no movement in 14+ days
- Identify roles approaching deadlines
- Surface patterns: where are interviews coming from? Where are cold submissions stalling?
