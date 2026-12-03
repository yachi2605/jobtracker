# Gmail → AI → Notion Job Application Tracker

A Google Apps Script that reads **individually labeled Gmail messages**, uses **Groq or Gemini only to extract the employer and job role**, and creates/updates a Notion job application tracker. **Gmail labels—not AI—determine application status.**

![Gmail to Apps Script + AI to Notion overview](assets/linkedin-workflow.png)

> Illustration only: the real code takes **status from Gmail labels**, not from AI. The API providers implemented here are **Groq and Gemini**; *Grok* and *OpenRouter* are **not** implemented in this version.

## What it does

- Maps Gmail labels to **Applied**, **Assessment**, **Interview**, and **Rejected**.
- Preserves **Application Date** and records newer status events in **Recent Update Date**.
- Stores Gmail message IDs in **Email Event Ledger**, so repeated scans skip logged messages.
- Updates a matched application only when the company **and** job role match confidently; otherwise creates a **review row** to avoid losing that labeled email.
- Handles Groq rate limits with retries; if AI fails, an unmatched message can still be saved for manual review.
- Offers read-only **preview** and **audit** functions before live writes.
- Can run automatically using an Apps Script time-driven trigger.

**Limitations:** An AI result can be inaccurate, a Gmail label can be wrong, and review rows may duplicate an existing job. This is a personal automation starter—not a fully validated production integration. Successful processing requires Gmail and Notion access, and API writes may still fail; run the audit and review the execution log. Email text is sent to your selected AI API provider when needed.

## 5-minute orientation

1. Read **[docs/SETUP.md](docs/SETUP.md)** from top to bottom.
2. Create a Notion database with the required properties (see **[docs/NOTION_SCHEMA.md](docs/NOTION_SCHEMA.md)**).
3. Create a Google Apps Script project and paste [`Code.gs`](Code.gs).
4. Enable the **Gmail API** under Apps Script **Services (+)**.
5. Add your personal keys and settings in **Project Settings → Script Properties** using **[docs/SCRIPT_PROPERTIES.md](docs/SCRIPT_PROPERTIES.md)**.
6. Run **`testConnections`** → **`auditJobEmailsByRange`** → **`previewJobEmailsByRange`**.
7. Check proposed changes; only then run **`syncEmailsByRangeLive`**.

### Flow

```mermaid
flowchart LR
  A[Label Gmail message] --> B[Apps Script scans message IDs]
  B --> C{Existing Notion application?}
  C -->|Confident match| D[Update application + event ledger]
  C -->|No match| E[AI extracts company + role]
  E --> F[Create application or REVIEW row]
  D --> G[(Notion Job Application CRM)]
  F --> G
```

### Label → Status mapping

| Gmail label | Notion Status |
| --- | --- |
| `coachapplied` | Applied |
| `iapplied` / `lapplied` | Applied (two naming variants) |
| `oa` (Gmail `OA`) | Assessment |
| `interview` | Interview |
| `rejection` | Rejected |
| `receipt` | Applied **only if these really are application confirmations** |

Edit `JOB_TRACKER.labels` in `Code.gs` to match **your** labels. Remove `receipt` if it isn't reliably job-related. Avoid multiple conflicting status labels on the same message; the script logs conflicts and chooses the highest-priority label.

### Buttons/functions in Apps Script

| Function | Effect |
| --- | --- |
| `testConnections` | Checks Gmail and Notion connectivity; no Notion writes |
| `testGroqConnection` | Sends a small test request to Groq |
| `auditJobEmailsByRange` | Counts labeled emails vs already logged Gmail message IDs; no AI / Notion writes |
| `previewJobEmailsByRange` | Read-only preview of proposed application creates/updates |
| `syncEmailsByRangeLive` | **Writes** the selected date range to Notion |
| `syncEmailsByDate` | Uses `JOB_BACKFILL_DATE`; live only when `JOB_BACKFILL_PREVIEW=false` |
| `installDailyTrigger` | Installs a **live** scheduled job sync, once a day |
| `installJobTrackerTrigger` | Installs a **live** scheduled job sync, every 15 minutes |
| `stopJobTrackerTrigger` | Removes those scheduled sync triggers |

**Date-range warning:** Manual range functions use `JOB_SCAN_START_DATE` and `JOB_SCAN_END_DATE` (inclusive). A scheduled sync (`syncJobApplications`) instead scans a rolling **14-day** range; those date Script Properties do not control scheduled scans.

## Privacy, safety, and sharing

- **Do not commit your Script Properties, API keys, Gmail exports, personal Notion records, or `.clasp.json`**.
- Never share your own Google Apps Script editor/project with an internet stranger; let others create their own copy.
- This repository includes **only code, generic documentation and a public workflow graphic**—no actual credentials or email content.
- The source contains your own label conventions; edit them before running.
- API quotas and free usage allowances change. This repository does not guarantee free usage, unlimited requests, zero duplicates, or that every email was delivered to Notion.
- Code does **not** currently implement Grok or OpenRouter; don't advertise those integrations as available.
- To publish on GitHub, see **[docs/PUBLISH_TO_GITHUB.md](docs/PUBLISH_TO_GITHUB.md)**.

### Additional guides

- [Start-to-finish setup](docs/SETUP.md)
- [Notion properties / schema](docs/NOTION_SCHEMA.md)
- [Script Properties example](docs/SCRIPT_PROPERTIES.md)
- [Troubleshooting common errors](docs/TROUBLESHOOTING.md)
- [Using it safely + privacy](docs/PRIVACY_AND_LIMITATIONS.md)
- [Publish the folder to GitHub](docs/PUBLISH_TO_GITHUB.md)

## License

No license has been selected in this starter kit. Before distributing widely, choose a license you are comfortable with (for example MIT) and add a `LICENSE` file. **No license** usually means others may view the public repository, but they don't automatically receive permission to reuse the code. See `docs/PUBLISH_TO_GITHUB.md`.
# jobtracker
