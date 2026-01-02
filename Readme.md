# Send Weekly Hiring Manager Reports with BreezyHR Data to Email

This workflow sends each hiring manager a weekly email overview of their open roles including pipeline totals, per‑position summaries, interviews scheduled for the next week, and stuck candidates (no movement ≥ 7 days). It uses the Breezy HR API to fetch positions, candidates, and events, determines hiring managers per position (with fallback mapping), aggregates results per manager, and then either previews or sends HTML email digests. The process runs every Monday at 07:30 (Asia/Kolkata) with optional dry‑run previews and rate‑limited email sends. :contentReference[oaicite:1]{index=1}

---

## Who’s It For

- Hiring managers who want one consolidated weekly snapshot instead of multiple fragmented updates.
- Talent and recruiting teams using Breezy HR who need pipeline hygiene and forecast readiness at a glance.
- Operations partners who prefer standardized emails with HTML formatting and text fallbacks. :contentReference[oaicite:2]{index=2}

---

## How It Works

1. **Cron Trigger** — Runs every Monday at 07:30 IST.
2. **Fetch Open Positions** — Breezy HR `Positions` API node fetches open roles according to configured filters.
3. **Determine Hiring Manager** — For each position, the workflow looks for a hiring manager within the team; if none, a fallback map is used.
4. **Candidate Aggregation** — For each position, it fetches candidates and computes stage counts, marking candidates as “stuck” if they haven’t moved in `STUCK_AFTER_DAYS`.
5. **Interview Events** — Fetches position events and identifies those that look like interviews scheduled in the next calendar week.
6. **Aggregate by Manager** — Results are grouped per hiring manager; HTML digest emails are built.
7. **Send or Dry Run** — If `DRY_RUN` is true, a preview is output; otherwise email digests are sent with a rate limit between emails. :contentReference[oaicite:3]{index=3}

---

## How to Set Up

1. **Add Credentials in n8n:**
   - **HTTP Header Auth for Breezy HR** — Use `Authorization: Bearer <YOUR_TOKEN>` in credentials.
   - **SMTP (Gmail)** — For sending the weekly digests.
2. **Configure “Set: Config” Variables:**
   - `BREEZY_API_BASE` = `https://api.breezy.hr/v3`
   - `COMPANY_ID` = your Breezy company ID
   - `TIMEZONE` = your timezone (e.g., `Asia/Kolkata`)
   - `INCLUDE_ONLY_OPEN` = `true` (filters open positions)
   - `USE_BREEZY_HM_DETECTION` = `true`
   - `HM_FALLBACK_MAP_JSON` = JSON map of fallback position → manager email (e.g., `{ "Default": "[email protected]" }`)
   - `STUCK_AFTER_DAYS` = number of days without candidate movement before “stuck” (e.g., `7`)
   - `INTERVIEW_EVENT_KEYWORDS_CSV` = comma‑separated interview keywords (e.g., `interview`)
   - `SMTP_FROM`, `SUBJECT_TEMPLATE`, `INTRO_TEMPLATE`, `OUTRO_TEMPLATE`
   - `DRY_RUN` = `false` to send actual emails; `true` for preview
   - `RATE_LIMIT_EMAIL_SECONDS` = number of seconds between sends
3. **Activate the Workflow** in n8n. :contentReference[oaicite:4]{index=4}

---

## Requirements

- Breezy HR API token with access to positions, candidate, teams and event scopes.
- SMTP (e.g., Gmail) configured in n8n for sending emails.
- An n8n instance (cloud or self‑hosted) with HTTP Header Auth and SMTP credentials configured. :contentReference[oaicite:5]{index=5}

---

## How to Customize

- **Schedule** — Change the Cron expression to run on a different day/time.
- **Scope** — Set `INCLUDE_ONLY_OPEN=false` to include positions in other states.
- **Interview Detection** — Add more keywords to `INTERVIEW_EVENT_KEYWORDS_CSV` to match your organization’s event naming.
- **Stuck Threshold** — Modify the number of days (`STUCK_AFTER_DAYS`) after which a candidate is considered “stuck”.
- **Templates & Subjects** — Update `SUBJECT_TEMPLATE`, `INTRO_TEMPLATE` and `OUTRO_TEMPLATE` for personalized email formatting.
- **Fallback Map** — Expand `HM_FALLBACK_MAP_JSON` for more granular fallback values. :contentReference[oaicite:6]{index=6}

---

## Add‑Ons

- **Slack Delivery** — Post a weekly summary to a Slack channel or DM alongside the email.
- **CSV Attachments** — Attach per‑manager CSV files showing positions and candidates for offline analysis.
- **Manager CC Options** — CC recruiting leads or HR partners on emails for visibility.
- **Dashboard Writeback** — Log weekly metrics to Google Sheets for dashboards or analytics.
- **Custom Windows** — Run different future interview windows, e.g., next 2 weeks instead of 1. :contentReference[oaicite:7]{index=7}

---

## Use Case Examples

- Hiring managers who want one email summarizing open roles and upcoming interviews rather than multiple notifications.
- Recruiting operations teams keeping track of pipeline health and identifying stalled candidates for dismissal or follow‑up.
- Leadership reviews that use a weekly snapshot of hiring progress for Monday stand‑ups or reports. :contentReference[oaicite:8]{index=8}

---

## Common Troubleshooting

| **Issue**                    | **Possible Cause**                                         | **Solution**                                                         |
| ---------------------------- | ---------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------- |
| No emails sent               | `DRY_RUN=true`                                             | Set `DRY_RUN=false` to enable email sends.                           |
| Missing HM recipients        | Hiring manager not found via API and no fallback map entry | Add mapping for position to HM email in `HM_FALLBACK_MAP_JSON`.      |
| Interviews list is empty     | Enterprise Breezy HR uses different event labels           | Add matching event labels to `INTERVIEW_EVENT_KEYWORDS_CSV`.         |
| Stuck candidates not flagged | Threshold too high or no candidate movement timestamps     | Lower `STUCK_AFTER_DAYS` or verify activity timestamps.              |
| API errors                   | Invalid or expired Breezy HR token                         | Recreate HTTP Auth credential with a valid token.                    |
| Emails fail                  | SMTP issues or provider limits                             | Check SMTP credentials, from address permission and provider limits. | :contentReference[oaicite:9]{index=9} |

---

## Need Help?

If you’d like assistance tuning interview filters, adjusting grouping logic, adding Slack summaries, CSV exports, or advanced dashboards, reach out to our n8n workflow experts at **WeblineIndia** — we’re happy to help tailor this workflow to your stack and requirements. :contentReference[oaicite:10]{index=10}

---
