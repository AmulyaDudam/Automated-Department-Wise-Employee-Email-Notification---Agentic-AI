# Automated Department-Wise Employee Email Notification

An n8n workflow that reads employee records from Google Sheets, routes them by department, checks employee status, and sends department-specific email notifications using Gmail.

## Problem Statement

Companies may need to send different email notifications to employees based on their department. Doing this manually for every employee can be repetitive and time-consuming.

This workflow automates the process by reading employee data, routing each record to the relevant department, checking whether the employee is Active, and sending the appropriate email only when the status condition is met.

## Workflow

![n8n workflow execution screenshot](screenshots/workflow-output.webp)

**Workflow path:**

`Manual Trigger → Google Sheets (Get rows) → Switch (Department) → If (Active Status) → Gmail`

### Nodes in the workflow

1. **Manual Trigger** — starts the workflow when Execute Workflow is clicked.
2. **Google Sheets: Get row(s) in sheet** — retrieves employee records.
3. **Switch** — routes each row based on the `Department` field into HR, Sales, or IT.
4. **If / If1 / If2** — checks whether `Status` equals `Active` for the department branch.
5. **Gmail: Send a message** — sends an email to the employee in the corresponding department branch.

## Sample Input

The spreadsheet should contain these columns:

| Name | Email | Department | Status |
|---|---|---|---|
| Rahul | rahul@example.com | HR | Active |
| Priya | priya@example.com | IT | Active |
| Arjun | arjun@example.com | Sales | Active |
| Sneha | sneha@example.com | IT | Inactive |
| Kiran | kiran@example.com | HR | Active |

A sample CSV is available in [`sample-data/employee-data.csv`](sample-data/employee-data.csv). You can import it into Google Sheets for testing.

## Routing and Status Rules

- `Department = HR` → HR branch
- `Department = Sales` → Sales branch
- `Department = IT` → IT branch
- `Status = Active` → continue to Gmail and send the message
- `Status = Inactive` → follow the false output; no department email is sent
- Any other department value is not matched by the three Switch rules

## Email Configuration in the Current Workflow

The uploaded workflow JSON contains these current subject/body settings:

| Department | Subject | Message |
|---|---|---|
| HR | HR Team | Hello [Department] Team!! Its great working with you. Thank you for your hard work!! |
| Sales | Sales Team | Hello [Department] Team!! Its great working with you. Thank you for your hard work!! |
| IT | IT Team | Hello [Department] Team!! Its great working with you. Thank you for your hard work!! |

The message expression uses the employee's `Department` value. If you'd like the greeting to include each employee's name, change the body expression to use the `Name` field, for example: `Hello {{ $json.Name }}, ...`

## Repository Contents

```text
automated-department-wise-employee-email-notification/
├── README.md
├── requirements.md
├── LICENSE
├── .gitignore
├── workflow/
│   └── department-wise-email-notification.json
├── screenshots/
│   └── workflow-output.webp
└── sample-data/
    └── employee-data.csv
```

## Import and Setup

1. Open your n8n workspace.
2. Choose **Import from File** and select `workflow/department-wise-email-notification.json`.
3. Open the Google Sheets node and connect your own Google Sheets credentials.
4. Select your own spreadsheet and worksheet, or replace the placeholder Sheet ID in the node configuration.
5. Confirm the spreadsheet has `Name`, `Email`, `Department`, and `Status` columns.
6. Connect your Gmail account to each Gmail node.
7. Review the Switch rules and confirm the department values match your sheet exactly (`HR`, `Sales`, `IT`).
8. Review each If node to confirm it checks `Status` equals `Active`.
9. Verify the recipient expression uses the employee's email field.
10. Test with sample records and a test inbox before using real employee data.

## Requirements

- n8n
- Google Sheets account/credentials
- Gmail account/credentials
- Spreadsheet with employee Name, Email, Department, and Status fields

See [`requirements.md`](requirements.md) for a setup checklist.

## Safety and Privacy

- The included workflow export has been cleaned of credential references and the original spreadsheet ID/URL.
- Never publish real employee records, OAuth tokens, API keys, or credential exports.
- Use fictional or anonymized records in public demos.
- Test email routing with a controlled mailbox before sending to employees.

## Learning Outcomes

- Building an n8n workflow with a manual trigger
- Reading spreadsheet records from Google Sheets
- Department-wise branching with a Switch node
- Status-based filtering with If nodes
- Sending customized emails with Gmail
- Testing and documenting workflow automation
