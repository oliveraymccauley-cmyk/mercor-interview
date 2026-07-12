# Practice Exercise: Data Debugging — Task Completion Discrepancy

**Time limit: 60 minutes work + 15 min presentation to an engineer**

## Scenario
Mercor's ops dashboard reports daily "completed tasks" counts per project, sourced from `ops_dashboard_daily_summary.csv`. An engineer on the platform team flagged that these numbers don't match the raw event log (`raw_task_events.csv`) — the dashboard is undercounting relative to what's actually in the raw data, and the gap seems to be growing over the past couple weeks.

You've been asked to figure out **why the two don't reconcile**, quantify how much each contributing factor explains, and recommend a fix.

## Files
- `raw_task_events.csv` — event-level log, one row per task submission event, timestamped in UTC
- `ops_dashboard_daily_summary.csv` — daily aggregated counts per project, as currently shown on the ops dashboard

## Deliverable
Be ready to present for 15 minutes, covering:
1. What's actually causing the discrepancy (there is more than one contributing factor)
2. How you found each one — show your actual queries/code, not just conclusions
3. Roughly how much of the total gap each factor explains
4. What you'd recommend to fix it

## Constraints
- Use any tool you want — SQL, Python, notebook, AI assistance — the same as the real round allows
- Budget your time: don't spend the full hour exploring before starting to test hypotheses
- Assume the engineer you're presenting to built part of this pipeline and will ask precise follow-up questions

## Note for practice purposes
This dataset has multiple real, independently-findable root causes baked in — not just one. A strong answer finds more than one and quantifies each separately rather than stopping at the first plausible explanation.
