# Script Properties reference

Enter these in **Google Apps Script → Project Settings → Script Properties**, never in `Code.gs` or a committed `.env` file. The values below are examples/placeholders—**not usable secrets**.

| Property | Example | Required? / behavior |
| --- | --- | --- |
| `NOTION_TOKEN` | `<YOUR_NOTION_INTEGRATION_TOKEN>` | **Required** to read/write Notion |
| `JOB_NOTION_DATA_SOURCE_ID` | `<YOUR_OWN_DATA_SOURCE_ID>` | Optional, recommended if auto-discovery is ambiguous |
| `JOB_AI_PROVIDER` | `groq` | `groq` (default), `gemini`, `auto` (Groq then Gemini), `none` (save uncertain rows for review) |
| `GROQ_API_KEY` | `<YOUR_GROQ_KEY>` | Required with `groq`; needed as primary in `auto` |
| `JOB_GROQ_MODEL` | `openai/gpt-oss-20b` | Default Groq model; check current account availability |
| `GEMINI_API_KEY` | `<YOUR_GEMINI_KEY>` | Required with `gemini`; optional fallback with `auto` |
| `JOB_MODEL` | `gemini-2.5-flash-lite` | Default Gemini model in the source; check current account availability |
| `JOB_SCAN_START_DATE` | `2026-11-01` | Manual sync/audit/preview inclusive range start |
| `JOB_SCAN_END_DATE` | `2026-11-07` | Manual sync/audit/preview inclusive range end |
| `JOB_SCAN_MAX_EMAILS` | `5` | Max **pending** emails processed per execution, regardless of number found |
| `JOB_SCAN_MAX_MESSAGES_SEARCHED` | `2000` | Hard scan budget across label queries; check `search truncated` |
| `JOB_SCAN_PREVIEW` | `true` | Default for the internal runner only. Named `preview...` is always preview; named `...Live` is always live. |
| `JOB_BACKFILL_DATE` | `2026-11-05` | Used by `syncEmailsByDate` |
| `JOB_BACKFILL_PREVIEW` | `true` | Set to `false` to make `syncEmailsByDate` write |

Do not put the angle-bracket placeholders into Script Properties as real credentials. Obtain your own API keys first.

**Recommended first test:** set `JOB_AI_PROVIDER=groq`, `JOB_SCAN_MAX_EMAILS=5`, a short date range, and run `previewJobEmailsByRange`.

**Triggers:** `syncJobApplications` always runs in **live** mode for the trailing **14 days** as configured in `JOB_TRACKER.daysBack`; it doesn't use `JOB_SCAN_START_DATE`/`JOB_SCAN_END_DATE`.

**Free usage:** Provider rate limits and billing may change. You are responsible for reviewing the selected API's pricing, rate limit, and data-handling terms. The script does **not** implement OpenRouter or Grok.
