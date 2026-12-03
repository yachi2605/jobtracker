# Notion database schema

The script expects a database/data source named **Job Application CRM** by default. You can change `JOB_TRACKER.name` in `Code.gs` if your database has another name, or use `JOB_NOTION_DATA_SOURCE_ID` for a deterministic target.

## Required before first run

| Exact column name | Notion type | Notes |
| --- | --- | --- |
| `Company` | **Title** | Rename the database's title column to Company. |
| `Job role` | **Text / Rich text** | Must be `rich_text` in the Notion API. |
| `Status` | **Status, Select, or Multi-select** | The code supports all three. Add `Applied`, `Assessment`, `Interview`, `Rejected` as options. |

**Recommended:** Prefer Status or Select for newly created databases, since a job should have one current stage. This project also supports existing **multi-select** columns and writes one status value.

## Created automatically on first live run, if missing

| Exact column name | Notion type | Function |
| --- | --- | --- |
| `Application Date` | Date | Earliest known application event, preserves an existing date |
| `Recent Update Date` | Date | Newer stage changes, when appropriate |
| `Pipeline History` | Text / Rich text | Chronological stage path when assessment/interview is present |
| `Email Event Ledger` | Text / Rich text | One line per processed Gmail message: ISO date, status, ID |
| `Review Reason` | Text / Rich text | Flags unmatched / uncertain email and explains what to check |

These property names are **case-sensitive**. Other columns, such as Job link, Resume file, Description and notes, are optional and are left alone by this script.

## How to find the data source ID

The **Notion database ID** and the newer API **data source ID** are different concepts. The script uses the Notion API version `2025-09-03`. If you have just one accessible data source with the exact title `Job Application CRM`, the script can usually discover it. If multiple sources match, use `JOB_NOTION_DATA_SOURCE_ID` set to *your* actual data source ID. Do not copy the maintainer's ID or database URL.

## Important safeguards

- Each message event is stored in `Email Event Ledger`; this is not a page-body log.
- If an employer/job title cannot be matched confidently, the script may create a **separate review row** with the Gmail label's status.
- This preserves the event but **does not guarantee a unique application row** until you manually reconcile review duplicates.
- `Application Date` should be derived from an actual Applied email, not from the Notion page creation date.
- You can hide or show `Email Event Ledger` and `Review Reason` in Notion view settings.
