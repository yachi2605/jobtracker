# Set up your own copy (beginner guide)

**You will need:** a Google account with Gmail, a Notion workspace, a Notion integration token, and either a Groq or Gemini API key (or use `JOB_AI_PROVIDER=none` to save labeled emails as review rows without AI).

## 1 — Prepare Notion

1. Create a full-page database named **Job Application CRM** (the default project name).
2. Create/verify the columns listed in [NOTION_SCHEMA.md](NOTION_SCHEMA.md). Make **Company** the *title* property, **Job role** rich text, and **Status** status/select/multi-select. Create the statuses `Applied`, `Assessment`, `Interview`, `Rejected`.
3. Create an internal Notion integration with permission to read, insert and update content. From the database's sharing/connections menu, grant that integration access to your database.
4. Copy your integration secret (private) and, optionally, the Notion **data source ID**. With Notion API versions that use `/data_sources/`, this is not necessarily the same as the database ID. You can leave the ID unset if there is exactly one accessible data source named `Job Application CRM`.

## 2 — Prepare Gmail labels

In Gmail, create and apply the labels you want to sync. The default label names and corresponding statuses are in the [README](../README.md). **At minimum, create one label that matches a key in `JOB_TRACKER.labels`.**

The script inspects labels on individual Gmail **messages**, not only thread titles. Re-labeling older conversations can change what the scan sees; ensure the correct message has the correct label. If `receipt` includes purchase receipts or non-job messages, **remove** it from the mapping before scanning.

## 3 — Create an Apps Script project

1. Go to <https://script.google.com/home> → **New project**.
2. Open `Code.gs`, remove the starter content, and paste the contents of [the Code.gs file](../Code.gs).
3. In the left sidebar, select **Services (+)** → add **Gmail API** (Advanced Service). Some standard Google Cloud projects also require you to enable the Gmail API in Google Cloud.
4. Save the script. The repo's `appsscript.json` is an optional reference manifest for users of `clasp`; manual copy/paste users do **not** need to modify the manifest.
5. On first run, Google will ask you to review and grant the script access. Review permissions carefully; this code reads Gmail and can write to Notion.

## 4 — Add your own credentials securely

Go to Apps Script **Project Settings (gear icon) → Script Properties → Add script property**.

Set at least:

| Key | Example value | Notes |
| --- | --- | --- |
| `NOTION_TOKEN` | *(your secret)* | Required. Never put actual value in GitHub. |
| `JOB_AI_PROVIDER` | `groq` | `groq`, `gemini`, `auto` (Groq then Gemini), or `none` |
| `GROQ_API_KEY` | *(your secret)* | Required for `groq` or `auto` primary provider |
| `JOB_GROQ_MODEL` | `openai/gpt-oss-20b` | Example; choose a model supported by your provider/account |
| `JOB_SCAN_START_DATE` | `2026-11-01` | **Example only**; replace with your own dates |
| `JOB_SCAN_END_DATE` | `2026-11-07` | **Example only**; inclusive |
| `JOB_SCAN_MAX_EMAILS` | `5` | Start with a small batch |
| `JOB_SCAN_PREVIEW` | `true` | Preview is always read-only if invoked with `previewJobEmailsByRange` |

If using Gemini, set `GEMINI_API_KEY` and optionally `JOB_MODEL` instead. See [SCRIPT_PROPERTIES.md](SCRIPT_PROPERTIES.md) for the complete table.

## 5 — Test without modifying Notion

1. Select `testConnections` from the Apps Script function dropdown; click **Run**. This should confirm a Notion data source and the Gmail API.
2. Optional: select `testGroqConnection` to confirm the model/key are accessible. This invokes the AI API but does **not** modify Notion.
3. Select `auditJobEmailsByRange`; confirm there are eligible messages and no unexpected missing Gmail labels.
4. Select `previewJobEmailsByRange`; review `PREVIEW CREATE`, `PREVIEW CREATE REVIEW`, `PREVIEW MATCH`, and `TOTALS`. **Do not proceed** if you see suspicious company/role matches.

## 6 — First live sync (writes to Notion)

1. Keep the max batch at 5–10 messages.
2. Select **`syncEmailsByRangeLive`** → **Run**.
3. Open your Notion database and check a new entry and an updated existing entry. Also inspect `Email Event Ledger`, `Review Reason`, `Application Date`, `Recent Update Date` and status.
4. Run `auditJobEmailsByRange` again to see progress. Repeat preview → live → audit for additional messages, increasing `JOB_SCAN_MAX_EMAILS` after verifying correctness.
5. **Important:** `syncEmailsByRangeLive` writes even when the `JOB_SCAN_PREVIEW` property is `true`. The **function** determines live vs preview behavior.

When the historical sync is complete and review rows are reconciled, you can run `installDailyTrigger` to schedule a rolling 14-day live scan. Don't install a trigger until you understand the effect and have tested the script.

## 7 — Share your setup, not your credentials

Send friends this GitHub repository URL. They should make their **own** Notion integration, Gmail labels and API keys. Never send a shared live Apps Script project that has your credentials stored in Script Properties.

## Official references

- <https://developers.google.com/apps-script/advanced/gmail>
- <https://developers.google.com/apps-script/guides/properties>
- <https://www.notion.com/help/create-integrations-with-the-notion-api>
