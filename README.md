# Customer Inquiry Routing & Notification Workflow (n8n)

An n8n automation that receives customer inquiries through a Webhook, organizes the incoming information, categorizes requests into different service areas, and processes them using Gmail and Google Sheets.

The workflow is designed to help businesses manage inquiries related to AI Automation, Website Development, and AI Training without manually sorting every request.

This is one of my practical automation learning projects as a beginner AI Automation Specialist. I'm learning how to build workflows with n8n and connect different applications to simplify business processes.

## What it does

1. **Webhook** — Receives incoming customer inquiry data from an external form or application.
2. **Edit Fields** — Organizes and prepares the incoming customer information into structured fields.
3. **Switch** — Checks the inquiry category and routes requests into three different service paths:
   - AI Automation
   - Website Development
   - AI Training
4. **Merge** — Combines the incoming data from the connected Switch routes using the Combine mode.
5. **IF** — Evaluates a condition and determines which path the workflow should follow.
6. **Send a message1 (Gmail)** — Sends an email through Gmail when the IF condition is TRUE.
7. **Send a message (Gmail)** — Sends another email through Gmail when the IF condition is TRUE.
8. **Append row in sheet (Google Sheets)** — Adds customer inquiry information to a Google Sheet when the IF condition is FALSE.

## Workflow diagram

```text
Webhook
   |
Edit Fields
   |
Switch (Rules)
   |
   |---- AI Automation
   |---- Website Development
   |---- AI Training
   |
Merge (Combine)
   |
IF (Condition)
   |
   |---- TRUE
   |       |---- Send a message1 (Gmail)
   |       |
   |       |---- Send a message (Gmail)
   |
   |---- FALSE
           |
       Append row in sheet
       (Google Sheets)
```

## Requirements

- An [n8n](https://n8n.io/) instance (cloud or self-hosted).
- An external form or application capable of sending data to an n8n Webhook.
- A Google account with:
  - Gmail OAuth2 credentials.
  - Google Sheets OAuth2 credentials.
- A Google Sheet configured to store customer inquiry information.
- Incoming customer data containing the fields required by the Edit Fields and subsequent nodes.

## Setup

1. Import the workflow JSON file into your n8n instance (**Workflows → Import from File**).
2. Open the **Webhook** node and configure the webhook URL.
3. Connect your external form or application to the Webhook.
4. Configure the **Edit Fields** node to organize the incoming customer data.
5. Configure the **Switch** node with rules for the three inquiry categories:
   - AI Automation
   - Website Development
   - AI Training
6. Configure the **Merge** node to combine the connected inputs.
7. Open the **IF** node and configure the condition that determines which branch executes.
8. Set up Gmail OAuth2 credentials in both Gmail nodes.
9. Set up Google Sheets OAuth2 credentials in the **Append row in sheet** node.
10. Select your Google spreadsheet and worksheet in the Google Sheets node.
11. Test the workflow using sample customer inquiries.
12. Activate the workflow after confirming that the nodes execute as expected.

## Known limitations / things I'm still improving

Since this is a learning project, there are a few areas I plan to improve as I gain more experience:

- The workflow currently uses rule-based routing through the Switch node rather than an AI-powered classification agent.
- The IF node depends on a configured condition. Only the matching branch executes during a workflow run.
- The two Gmail nodes are connected to the TRUE output, so both can execute when that branch is selected. Their individual email purposes depend on their configurations.
- The Google Sheets node is connected to the FALSE output, so it only executes when the IF condition evaluates to FALSE.
- There is no dedicated error-handling process for failed Gmail or Google Sheets operations.
- Customer data validation and duplicate detection can be improved.
- The workflow needs further testing with different inquiry categories and IF conditions.

## Possible next steps

- Integrate an AI Agent to understand and classify customer inquiries automatically.
- Add customer data validation before processing inquiries.
- Improve email notifications with personalized customer information.
- Add a duplicate-checking step to prevent repeated records in Google Sheets.
- Introduce error handling and failure notifications.
- Add a human handoff process for inquiries requiring personal attention.
- Improve the workflow to support more business service categories.

## Tech stack

- [n8n](https://n8n.io/) — Workflow automation platform.
- [Webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/) — Incoming data trigger.
- [Gmail](https://www.google.com/gmail/about/) — Email notifications.
- [Google Sheets](https://www.google.com/sheets/about/) — Customer inquiry storage.

## Learning objectives

Through this project, I'm developing practical skills in:

- Workflow design and automation.
- Webhook integrations.
- Data transformation using Edit Fields.
- Conditional logic using Switch and IF nodes.
- Combining data using Merge.
- Integrating Gmail and Google Sheets.
- Testing and troubleshooting n8n workflows.

---



**Focus:** AI Automation | Cyber Security | Tech Support

*Learning, building, and creating practical technology solutions one workflow at a time.*
