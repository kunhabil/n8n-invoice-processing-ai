# Invoice Processing Automation (n8n + Claude)

**Vendor invoices arrive by email. This workflow reads them with AI, checks them, files them and logs them, so a person only has to review instead of typing.**

**The goal: 15 minutes per invoice down to about 2**, including human review.

Built by **Tatkun Habila** with n8n and Anthropic Claude. 14 working nodes, plus a 2-node error handler.

![Full workflow](screenshots/full-diagram.png)

## The problem

Finance teams spend hours copying vendor invoices from email into spreadsheets or accounting software. It's slow, mistakes slip through (wrong totals, duplicates, miscoded expenses), and invoices get missed in busy inboxes.

## What the workflow does

**Intake**
1. **Gmail Trigger**: every 5 minutes, finds invoice / bill / receipt emails with PDF attachments that don't yet have the `invoices-processed` label.
2. **Split Attachments**: one item per PDF, so emails with several invoices are handled one by one.

**Extraction**

3. **Analyze Document (Claude)**: reads the PDF directly and returns JSON: vendor, invoice number, dates, currency, subtotal, tax, total and line items. It returns `null` instead of guessing, and marks unreadable documents. It tries 3 times. If one PDF still fails, it's marked **Manual Entry Required** and the rest carry on.

**Validation**

4. **Read Chart of Accounts**: loaded once per run.
5. **Read Invoice Log**: loaded once per run.
6. **Categorize, Validate & Build Record**: assigns account codes and categories by keyword, then flags:
   - missing vendor, invoice number, date or total
   - line items that don't add up to the subtotal, or subtotal + tax that doesn't equal the total
   - totals above the approval threshold
   - uncategorized line items
   - invoice dates in the future or older than 90 days
   - possible duplicates (same vendor + invoice number), in the log or in the same run

   Each invoice gets a status: **Ready for Review**, **Flagged** or **Manual Entry Required**.

**Output**

7. **Upload PDF**: archives the original to Google Drive as `Vendor_InvoiceNumber_Date.pdf`. If that fails, the invoice is still logged and flagged.
8. **Append to Invoice Log**: one row per invoice (19 columns, with Reviewed By / Reviewed Date for the approver).
9. **Needs Attention**: picks out anything not Ready for Review.
10. **Send Alert**: emails the reviewer about it immediately, with the flags, total and Drive link.
11. **Add Label**: labels the email `invoices-processed` so it's never handled twice.

**Daily Digest**

12–14. Every day at 08:00 (Africa/Lagos), one email summarises all invoices waiting for review: count, total value and a table.

**Error handling**: a separate Error Trigger workflow emails the admin with the workflow name, the failed step, what went wrong and a link to the run.

## Screenshots

| Section | Screenshot |
|---|---|
| Intake | ![](screenshots/01-intake.png) |
| Extraction | ![](screenshots/02-extraction.png) |
| Validation | ![](screenshots/03-validation.png) |
| Output | ![](screenshots/04-output.png) |
| Daily Digest | ![](screenshots/05-daily-digest.png) |

## Tech stack

n8n · Anthropic Claude · Gmail · Google Sheets · Google Drive

## Files

- `workflows/invoice-processing-lean.json`: the main workflow
- `workflows/invoice-processing-error-handler.json`: the error handler

## Setup

1. Import both JSON files into n8n (**Workflows → Import from File**).
2. Connect credentials: Gmail OAuth2, Google Sheets OAuth2, Google Drive OAuth2 and an Anthropic API key.
3. Create a Google Sheet with two tabs:
   - **Chart of Accounts**: `Keyword | Account Code | Account Name | Category`
   - **Invoice Log**: `Received Date | Vendor | Vendor Email | Invoice Number | Invoice Date | Due Date | Currency | Subtotal | Tax | Total | Account Code | Category | Line Items | Status | Flags | Drive Link | Email Message ID | Reviewed By | Reviewed Date`
4. Replace the placeholders: `YOUR_GOOGLE_SHEET_ID` (4 Sheets nodes), `YOUR_INVOICES_FOLDER_ID` (Upload PDF), the `invoices-processed` Gmail label ID (Add Label), and the reviewer email (Code node settings, Send Digest and the error handler).
5. Publish the error handler and set it as the main workflow's **Error Workflow**.
6. Send a test invoice, check the run, then publish.

No API keys or secrets are included in this repository.

## Adapting it

Works for any business that receives supplier invoices: accounting firms, clinics, restaurants, property managers, logistics and retail. Common extensions: Outlook instead of Gmail, QuickBooks / Xero instead of Google Sheets, or pushing approved invoices straight into the accounting system.

## Want this for your business?

I build AI automation systems for service businesses. Reach out on [LinkedIn](https://www.linkedin.com/in/tatkunhabila) or X [@_CooKun](https://x.com/_CooKun).

More work: [Speed to Lead AI workflow](https://github.com/kunhabil/n8n-speed-to-lead-ai) · [Lead Follow-Up and Nurture](https://github.com/kunhabil/n8n-lead-follow-up-ai)
