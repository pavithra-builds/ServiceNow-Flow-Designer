# Record Trigger Flow – Send Email for P3 Incident

## 1. Project Overview

This hands-on project demonstrates how to create a Record Trigger Flow in ServiceNow Flow Designer.

When a new Incident record is created with Priority P3, the flow automatically sends an email containing the Incident Number and Short Description using Data Pills.

## 2. Business Requirement

When a P3 (Moderate) Incident is created, automatically send an email notification with the Incident Number and Short Description.

## 3. Flow Configuration

| Configuration | Details |
|---|---|
| Flow Type | Record Trigger Flow |
| Trigger | Record Created |
| Table | Incident |
| Condition | Priority is P3 |
| Action | Send Email |

## 4. Trigger Configuration

- Trigger: Record
- Table: Incident
- Run Trigger: Created
- Condition: Priority is P3

## 5. Action Configuration

**Action:** Send Email

**Email Subject:**
P3 Incident Created - [Incident Number]

**Email Body:**

A new P3 incident has been created.

Incident Number: [Incident Number]

Short Description: [Short Description]

**Data Pills Used:**
- Number
- Short Description

## 6.Screenshots

 <img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/852f4e0b-857a-4891-8d10-eadf700c87f7" />

 
## 7. Expected Result

When a new Incident is created with Priority P3:

1. The Record Trigger Flow starts automatically.
2. The flow checks the Incident Priority.
3. If the Priority is P3, the Send Email action executes.
4. An email is sent containing the Incident Number and Short Description.

## 8. Testing

- Create a new Incident with Priority P3.
- Verify that the flow executes successfully.
- Check the email notification.
- Confirm that the Incident Number and Short Description appear correctly.

## 9. Skills Practiced

- ServiceNow Flow Designer
- Record Trigger
- Trigger Conditions
- Send Email Action
- Data Pills
- Flow Execution and Testing

## 10. Conclusion

Successfully created a Record Trigger Flow that automatically sends an email notification whenever a new P3 Incident is created.
