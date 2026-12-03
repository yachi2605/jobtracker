# Privacy & limitations

**Before using or sharing:**

- Gmail labels are a user-controlled signal, not a guarantee that an email is a real job application.
- The script can read recruiting email content and send a truncated body, sender and subject to **Groq or Gemini**, depending on `JOB_AI_PROVIDER`. Check each provider's terms and your organization's privacy policies before use.
- Notion receives extracted employer/role and Gmail-derived status. The `Email Event Ledger` stores raw Gmail message IDs, dates and status in Notion.
- If AI fails or a match is ambiguous, a **REVIEW** row may be created. That favors capturing messages over avoiding duplicates; reconcile rows manually.
- The program uses current Gmail labels. Gmail doesn't provide historical per-message label assignment timestamps; old labels changed today can affect today's re-scan results.
- Messages that fail Gmail, Apps Script or Notion operations may remain pending. Audit completion before assuming all messages are saved.
- The code is personal-scale and makes multiple Gmail API requests; quota, runtime limits and a scan cap apply.
- A user may have more than one application at an employer. Exact company/role extraction can still be wrong.
- The `receipt` label is enabled by default—**remove it** unless it exclusively means job application receipts in your Gmail.
- The script's free-tier behavior is not a pricing guarantee. Check provider limits and fees before starting.

## Security checklist for publishing on GitHub

- Search for `NOTION_TOKEN`, `GROQ_API_KEY`, `GEMINI_API_KEY`, `AIza`, `gsk_`, `secret_`, `Bearer`, your own email address, and personal names before committing.
- Variable names such as `GROQ_API_KEY` are fine; **actual key values are not**.
- Never commit actual Script Property values, Gmail exports, Notion exports, `.clasp.json`, or OAuth tokens.
- If a secret was accidentally committed, **revoke/rotate it immediately**. Removing the line in a later commit does not erase Git history.
- When sharing, send the GitHub link and tell recipients to create their own Apps Script project and credentials.
