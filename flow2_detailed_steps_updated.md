# Flow 2 — EscalationApprovalFlow_Response (Updated)
## Detailed Step-by-Step Setup Guide

> Runs automatically when the approver responds.
> Posts outcome to engineer via Teams and sends outcome notification email to team.

---

## Step 1 — Create the Flow

1. Go to **https://make.powerautomate.com** — select the **full environment**
2. Click **+ Create → Automated cloud flow**
3. Name: `EscalationApprovalFlow_Response`
4. Trigger: **When an approval response is received** (Approvals connector)
5. Click **Create**

---

## Step 2 — Filter for Escalation Approvals Only

1. Add **Condition** → rename `IsEscalationApproval`
2. Left: Expression → `startsWith(triggerBody()?['title'], 'Escalation Approval Request')`
3. Operator: `is equal to`
4. Right: `true`

In the **If no** branch: add **Terminate** → Status: `Cancelled`, Code: `NOT_ESCALATION`

All remaining steps go in the **If yes** branch.

---

## Step 3 — Initialize Variables

Add these **Initialize variable** actions inside the If yes branch:

**EngineerEmail**
- Name: `EngineerEmail`, Type: `String`
- Value: Expression → `triggerBody()?['itemLink']`

**ApprovalOutcome**
- Name: `ApprovalOutcome`, Type: `String`
- Value: Expression → `triggerBody()?['outcome']`

**ApproverComments**
- Name: `ApproverComments`, Type: `String`
- Value: Expression → `triggerBody()?['response/comments']`

**ApproverName**
- Name: `ApproverName`, Type: `String`
- Value: Expression → `triggerBody()?['response/responder/displayName']`

**TicketId**
- Name: `TicketId`, Type: `String`
- Value: Expression → `replace(triggerBody()?['title'], 'Escalation Approval Request — Ticket ', '')`

---

## Step 4 — Initialize Variable: NotificationEmails

This flow needs to notify the same team list as Flow 1 based on scope.
The scope is embedded in the approval title — extract it using a Compose action first.

1. Add **Compose** → rename `ExtractScope`
2. Input — Expression:
```
if(contains(triggerBody()?['title'], '[M365]'), 'M365', if(contains(triggerBody()?['title'], '[On-Prem M365]'), 'On-Prem M365', if(contains(triggerBody()?['title'], '[Azure]'), 'Azure', if(contains(triggerBody()?['title'], '[On-Prem Infra]'), 'On-Prem Infra', 'Unknown'))))
```
> This matches the scope value in brackets added to the approval title by Flow 1
> e.g. title = `Escalation Approval Request — Ticket INC4208143 [M365]`

3. Add **Initialize variable** → rename `Init_NotificationEmails`
4. Name: `NotificationEmails`, Type: `String`
5. Value — Expression:
```
if(or(equals(outputs('ExtractScope'), 'M365'), equals(outputs('ExtractScope'), 'On-Prem M365')), 'Amit.Maurya@insight.com;Puneet.Chhabra@insight.com;Yukti.Mishra@insight.com;Alberto.Gutierrez@insight.com;rajiv.saraiya@insight.com', 'dg-eu-gdn-leads@insight.com;Alberto.Gutierrez@insight.com;rajiv.saraiya@insight.com')
```
> M365 and On-Prem M365 → M365 team
> Azure and On-Prem Infra → Azure/Infra team

---

## Step 5 — Condition: Check Outcome

1. Add **Condition** → rename `CheckOutcome`
2. Left: Dynamic content → `ApprovalOutcome` variable
3. Operator: `is equal to`
4. Right: `Approve`

---

## Step 6 — YES Branch: Post Approved Teams Card

Inside the **If yes** branch:

1. Add **Post an Adaptive Card to a Teams chat or channel**
2. Post as: `Flow bot`, Post in: `Chat with Flow bot`
3. Recipient: Expression → `variables('EngineerEmail')`
4. Adaptive Card — paste:

```json
{
  "type": "AdaptiveCard",
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.5",
  "body": [
    {
      "type": "Container",
      "style": "good",
      "items": [
        {
          "type": "TextBlock",
          "text": "Escalation Request Approved",
          "weight": "Bolder",
          "size": "Large",
          "color": "Good"
        },
        {
          "type": "TextBlock",
          "text": "Your request has been approved. You may now proceed to raise the case with Microsoft.",
          "wrap": true,
          "isSubtle": true
        }
      ]
    },
    {
      "type": "FactSet",
      "spacing": "Medium",
      "facts": [
        { "title": "Ticket ID", "value": "@{variables('TicketId')}" },
        { "title": "Approved by", "value": "@{variables('ApproverName')}" },
        { "title": "Timestamp", "value": "@{utcNow()}" }
      ]
    },
    {
      "type": "Container",
      "style": "emphasis",
      "spacing": "Medium",
      "items": [
        { "type": "TextBlock", "text": "Approver Comments", "weight": "Bolder", "size": "Small" },
        { "type": "TextBlock", "text": "@{if(empty(variables('ApproverComments')), 'No comments provided.', variables('ApproverComments'))}", "wrap": true, "isSubtle": true }
      ]
    }
  ]
}
```

5. Add **Send an email (V2)** → rename `SendApprovedNotification`
6. Fill in:
   - **To:** `NotificationEmails` variable
   - **Subject:** `[Escalation APPROVED] Ticket @{variables('TicketId')}`
   - **Body:**
```
The escalation approval request for ticket @{variables('TicketId')} has been APPROVED.

Approved by: @{variables('ApproverName')}
Timestamp: @{utcNow()}
Comments: @{if(empty(variables('ApproverComments')), 'No comments provided.', variables('ApproverComments'))}

The engineer has been notified via Teams and may now proceed with Microsoft case creation.

This notification was generated automatically by the Ticket Analyzer Copilot Agent.
```

---

## Step 7 — NO Branch: Post Rejected Teams Card

Inside the **If no** branch:

1. Add **Post an Adaptive Card to a Teams chat or channel**
2. Post as: `Flow bot`, Post in: `Chat with Flow bot`
3. Recipient: Expression → `variables('EngineerEmail')`
4. Adaptive Card — paste:

```json
{
  "type": "AdaptiveCard",
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.5",
  "body": [
    {
      "type": "Container",
      "style": "attention",
      "items": [
        {
          "type": "TextBlock",
          "text": "Escalation Request Rejected",
          "weight": "Bolder",
          "size": "Large",
          "color": "Attention"
        },
        {
          "type": "TextBlock",
          "text": "Your request was not approved. Please review the comments and discuss next steps with your team lead.",
          "wrap": true,
          "isSubtle": true
        }
      ]
    },
    {
      "type": "FactSet",
      "spacing": "Medium",
      "facts": [
        { "title": "Ticket ID", "value": "@{variables('TicketId')}" },
        { "title": "Rejected by", "value": "@{variables('ApproverName')}" },
        { "title": "Timestamp", "value": "@{utcNow()}" }
      ]
    },
    {
      "type": "Container",
      "style": "warning",
      "spacing": "Medium",
      "items": [
        { "type": "TextBlock", "text": "Approver Comments", "weight": "Bolder", "size": "Small" },
        { "type": "TextBlock", "text": "@{if(empty(variables('ApproverComments')), 'No comments provided.', variables('ApproverComments'))}", "wrap": true }
      ]
    }
  ]
}
```

5. Add **Send an email (V2)** → rename `SendRejectedNotification`
6. Fill in:
   - **To:** `NotificationEmails` variable
   - **Subject:** `[Escalation REJECTED] Ticket @{variables('TicketId')}`
   - **Body:**
```
The escalation approval request for ticket @{variables('TicketId')} has been REJECTED.

Rejected by: @{variables('ApproverName')}
Timestamp: @{utcNow()}
Comments: @{if(empty(variables('ApproverComments')), 'No comments provided.', variables('ApproverComments'))}

The engineer has been notified via Teams.

This notification was generated automatically by the Ticket Analyzer Copilot Agent.
```

---

## Flow Structure Summary

```
Trigger: When an approval response is received
        ↓
IsEscalationApproval? No → Terminate
        ↓ Yes
Init variables:
  EngineerEmail, ApprovalOutcome, ApproverComments,
  ApproverName, TicketId
        ↓
ExtractScope from title → Init NotificationEmails
        ↓
CheckOutcome == "Approve"?
        ↓ Yes                      ↓ No
Post Approved Teams card    Post Rejected Teams card
Send Approved email         Send Rejected email
to NotificationEmails       to NotificationEmails
```

---

## Notification Email Recipients by Scope

| Scope | Recipients |
|---|---|
| M365 | Amit.Maurya@insight.com, Puneet.Chhabra@insight.com, Yukti.Mishra@insight.com, Alberto.Gutierrez@insight.com, rajiv.saraiya@insight.com |
| On-Prem M365 | Same as M365 |
| Azure | dg-eu-gdn-leads@insight.com, Alberto.Gutierrez@insight.com, rajiv.saraiya@insight.com |
| On-Prem Infra | Same as Azure |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Flow 2 not triggering | Check Approvals connector is connected in Data → Connections |
| NotificationEmails empty | Check ExtractScope Compose output matches expected scope values |
| Teams card not delivered | Verify engineer email is full UPN format |
| Title filter not matching | Verify Flow 1 title format matches exactly including spaces |
| Scope extraction wrong | Check title contains M365/Azure/On-Prem as expected from topic |
