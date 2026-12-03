# Troubleshooting

## The audit finds emails but no rows appear in Notion

- `auditJobEmailsByRange` is **read-only**. Use `previewJobEmailsByRange` to inspect proposed writes, then `syncEmailsByRangeLive` for real changes.
- A `MATCH` event updates an existing row—it doesn't create a new row.
- New unmatched messages may be stored in a `Review Reason` row; review your database **without filters**.
- Look for `ERROR` and `TOTALS` in the Apps Script execution log.
- `Email Event Ledger` is a *Notion property*, not a new page-body block.

## Gemini 429 / Groq 429

429 means you've hit a rate limit/quota. The code retries transient Groq limits and can save an unmatched email as a review row when AI fails, but limits are account-specific. Reduce batch size; space out runs; check provider usage. `JOB_AI_PROVIDER=auto` tries Groq then Gemini. `none` performs no AI extraction but still attempts conservative matching/review capture.

## Error: Notion Status must be status, select, or multi_select

Ensure your column is **named `Status`** and has one of those three Notion property types. Make sure status options include `Applied`, `Assessment`, `Interview`, `Rejected` exactly. The script uses `multi_select:[{name: ...}]` if your current database is multi-select.

## Gmail labels missing

Gmail labels must match keys in `JOB_TRACKER.labels` (case-insensitive). There are similar-looking `iapplied` and `lapplied` variants; only the label present in your mailbox is active. The script reports missing optional label names. Remove aliases you don't use, or edit the map to your actual labels. `receipt` is optional and should be removed if it covers non-job receipts.

## Pending count never reaches zero

Check for `ERROR` lines, Notion write errors, invalid Notion schema, wrong label, or insufficient match quality. Reruns use Gmail message IDs in `Email Event Ledger` to skip synced messages. A failed write remains eligible for a retry. REVIEW rows may be duplicates you must reconcile later.

## Wrong status or stage regression

Status comes from Gmail message labels; verify the *individual message* labels. If multiple status labels are found, the script reports a conflict and selects highest stage priority (`Rejected > Interview > Assessment > Applied`). Avoid conflicting labels on the same message.

## A scheduled trigger isn't scanning my historic date range

Scheduled `syncJobApplications` scans the **most recent 14 days**, not `JOB_SCAN_START_DATE` / `JOB_SCAN_END_DATE`. Run `syncEmailsByRangeLive` for manual historic backfills. Preview first.

## Error: Notion rich text exceeds maximum 100 chunks

A very long event ledger reached Notion rich-text limits. This starter version does not implement ledger archiving. Do not delete the ledger to force reprocessing; archive/extend persistence carefully before proceeding.

## Privacy reminder

Because the AI extraction sends snippets of your Gmail recruiting emails to an external AI provider, read their data-handling terms, and don't publish real email content or private logs.
