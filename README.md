# AI Invoice and Document Processor

## What this does
Automatically reads PDF invoices dropped into a Google Drive folder,
extracts all key data using Claude AI, and logs it to a Google Sheet.
Large invoices trigger an instant Slack alert. No manual data entry required.

## The problem it solves
Manual invoice data entry takes 15–20 minutes per invoice and is
error-prone. This pipeline processes each invoice in under 45 seconds
with 100% field accuracy.

## Measurable result
- Processing time: from ~18 minutes manual → under 45 seconds automated
- Data entry errors: eliminate
- Time saved per month (at 20 invoices): approximately 6 hours

## Tools used
- n8n Cloud (workflow automation)
- Claude API — claude-sonnet-4-5 (document extraction)
- Google Drive (file inbox and archive)
- Google Sheets (structured invoice database)
- Slack (large invoice alerts)

## How it works
1. PDF invoice dropped into Google Drive Invoices-Inbox folder
2. n8n detects the new file and downloads it
3. Text is extracted from the PDF
4. Claude reads the text and extracts all fields as structured JSON
5. Data is written to Google Sheets as a new row
6. If total amount exceeds $500, a Slack alert fires
7. File is moved to Invoices-Done folder

## Screenshots
<img width="1324" height="594" alt="AI Invoice and Document_processor" src="https://github.com/user-attachments/assets/1de78b5e-5313-4836-8447-7b0643f07eb3" />
<img width="1359" height="579" alt="invoice_log" src="https://github.com/user-attachments/assets/02571f01-3147-419e-baf5-21f7ce084391" />

