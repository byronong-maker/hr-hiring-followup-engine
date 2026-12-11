# HR Hiring Follow-up Engine (n8n)

An n8n workflow that checks every candidate stuck in the hiring pipeline each morning. If a hiring manager has sat on a candidate for 2 days, they get a Slack reminder. If nothing moves after that reminder, it escalates to HR. When the candidate is the one who went quiet, AI drafts a friendly follow-up email, but it only goes out after someone in HR approves it in Slack. Every action is written to an audit log.

> Demo build with made-up candidates. The pipeline lives in a Google Sheet so it runs without an ATS, and the same logic works on top of any ATS that can export or sync to a sheet.

![Workflow canvas](screenshots/01-workflow-canvas.png)

## How it works

```mermaid
flowchart LR
    T[Schedule: daily 9am] --> A[Get Waiting Candidates<br/>Google Sheets]
    A --> B[Calculate Days Waiting]
    B --> C{Route by Rule}
    C -->|Already reminded| E[Slack: escalate to HR] --> E2[Mark Escalated] --> L[Write Audit Log]
    C -->|2+ days waiting| R[Slack: remind hiring manager] --> R2[Mark Reminded] --> L
    C -->|2+ days waiting| W{Waiting on candidate?}
    W -->|Yes| G[Gemini drafts follow-up email]
    G --> H[Slack: HR approves or rejects<br/>workflow waits]
    H --> P{Approved?}
    P -->|Yes| M[Gmail: send to candidate] --> D[Log Email Decision]
    P -->|No| D
```

1. **Read the pipeline.** Every morning at 9am the workflow pulls all candidates with status `Waiting` from the Candidates tab.
2. **Count the days.** It works out how many days each candidate has been in their current stage from `stage_since`.
3. **Route by rule.**
   - **Escalate:** the candidate was already reminded once (`reminder_level` 1 or more), so the hiring manager ignored the first nudge. HR gets a message in `#hr-escalations` and the row is marked Escalated.
   - **Remind:** 2 or more days waiting with no reminder yet. The hiring manager gets a nudge in `#hr-reminders` and the row is marked Reminder 1 sent.
   - Anything under 2 days is left alone.
4. **Candidate follow-ups.** If the candidate is the one who hasn't replied (`waiting_on` = Candidate reply), Gemini writes a short, warm follow-up email under 90 words.
5. **Human approval.** The draft is posted in `#hr-approvals` with Approve and Reject buttons, and the workflow pauses until someone clicks. Nothing reaches a candidate without a person signing off.
6. **Send and log.** Approved emails go out through Gmail. Approved or not, the decision is written to the HR Log tab, along with every reminder and escalation.

## Setup

1. Import `workflows/hr-followup-daily-check.json` into n8n.
2. Make a Google Sheet with two tabs:
   - **Candidates**: columns from `sample-data/candidates.csv` (you can import that file to start)
   - **HR Log**: columns from `sample-data/hr-log-header.csv`
3. Replace `YOUR_GOOGLE_SHEET_ID` in the Sheets nodes with your sheet's ID.
4. Create three Slack channels (`#hr-reminders`, `#hr-escalations`, `#hr-approvals`) and replace the `YOUR_..._CHANNEL_ID` placeholders.
5. Connect your own Google Sheets, Slack, Gmail and Gemini credentials. None are included in the export.
6. Use **Execute workflow** to test, then publish so the 9am schedule takes over.

## Sample data

`sample-data/candidates.csv` has 5 made-up candidates that hit every path:

- C-101: 2+ days on interview feedback, gets a reminder
- C-102: same, older
- C-103: offer sent, waiting on the candidate, goes to the AI draft and Slack approval
- C-104: already reminded once, gets escalated
- C-105: hired, ignored because their status is Done

The `stage_since` dates are relative to when the demo was built, so update them to a few days before today when you test.

## Stack

n8n, Google Sheets, Slack (send and wait for approval), Gemini 3.5 Flash Lite, Gmail
