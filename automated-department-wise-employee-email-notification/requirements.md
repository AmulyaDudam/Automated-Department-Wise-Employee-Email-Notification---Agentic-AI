# Requirements and Setup Checklist

## Required services
- n8n workspace or self-hosted n8n
- Google Sheets account and a sheet containing employee data
- Gmail account connected through n8n credentials

## Spreadsheet columns
- `Name` — employee name
- `Email` — recipient email address
- `Department` — expected values: HR, Sales, IT
- `Status` — expected values: Active, Inactive

## Workflow rules
- Manual Trigger starts the workflow.
- Google Sheets node reads rows.
- Switch routes by Department.
- Each department branch uses an If node to test Status = Active.
- Gmail sends a department-specific message only from the true/active branch.
- Inactive records should not receive emails.

## Before running
- Import the workflow JSON into n8n.
- Reconnect Google Sheets and Gmail credentials.
- Select your own Google spreadsheet and worksheet.
- Check field names and capitalization.
- Confirm the three department routes and Active status checks.
- Verify Gmail recipients and subject/body content.
- Test with anonymized sample data and a controlled inbox.
- Keep credentials and real employee information private.
