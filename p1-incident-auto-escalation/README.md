# P1 Incident Auto Escalation – Flow Designer

## 1. Project Overview

This hands-on project demonstrates how to automate P1 Incident handling using ServiceNow Flow Designer.

When a new P1 (Critical) Incident is created, the flow checks whether the Service field is empty and executes the appropriate actions based on the condition.

## 2. Business Requirement

When a P1 Incident is created:

- Check whether the Service field is populated.
- If the Service is not empty, look up the corresponding Service record.
- Send an email notification.
- Create a follow-up task record.
- If the Service is empty, execute the Else branch and send an email notification.

## 3. Flow Configuration

| Configuration | Details |
|---|---|
| Flow Name | P1 Incident Auto Escalation |
| Flow Type | Record Trigger Flow |
| Trigger Table | Incident |
| Trigger | Record Created |
| Priority | P1 – Critical |
| Condition | Service is not empty |

## 4. Trigger Configuration

- Trigger: Record Created
- Table: Incident
- Condition: Priority is 1 – Critical

The flow automatically starts when a new P1 Incident is created.

## 5. Workflow Summary

### IF Condition – Service is Not Empty

1. **Lookup Service Record**
   - Look up the corresponding Service record.
   - Use the Service Sys ID from the Incident record.

2. **Send Email**
   - Send an email notification using the retrieved Service information.

3. **Create Task Record**
   - Create a follow-up task record.

### ELSE Condition – Service is Empty

1. **Send Email**
   - Execute the alternative email notification action when the Service field is empty.

## 6. Expected Result

- When a P1 Incident is created with a Service value, the flow looks up the Service record, sends an email, and creates a task.
- When a P1 Incident is created without a Service value, the Else branch executes and sends an email notification.

## 7. Screenshots

### P1 Incident Auto Escalation – Flow Designer

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/d4531949-dab8-48a6-be2f-35830151bd13" />

## 8. Skills Practiced

- ServiceNow Flow Designer
- Record Trigger Flow
- Incident Automation
- IF-ELSE Conditions
- Lookup Records
- Service Record Lookup using Sys ID
- Send Email Action
- Create Task Record
- Flow Execution and Testing

## 9. Conclusion

Successfully created a P1 Incident Auto Escalation flow using ServiceNow Flow Designer. Practiced conditional logic, Service record lookup, email notifications, and automated task creation.
