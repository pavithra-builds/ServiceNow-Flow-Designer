# Auto Assign Incident & Send Email

## 1. Project Overview

This project demonstrates how to automatically assign a P4 (Low Priority) incident to the Datacenter Engineering group and send email notifications to the assignment group and caller using ServiceNow Flow Designer.

## 2. Business Requirement

When a new incident is created with Priority = P4 (Low), the system should:

- Automatically assign the incident to the Datacenter Engineering group.
- Send an email notification to the assignment group.
- Send an email notification to the caller.

## 3. Flow Designer Configuration

**Flow Name:** Auto Assign Incident & Send Email

**Application:** Global

### Trigger
- Trigger: Record Created
- Table: Incident
- Condition: Priority is 4 - Low

### Actions

**Action 1 – Update Incident Record**
- Update the incident record.
- Set Assignment Group to Datacenter Engineering.

**Action 2 – Send Email to Assignment Group**
- To: Assignment group's email address.
- Subject: Incident assigned to Datacenter Engineering.
- Body: Incident details and assignment notification.

**Action 3 – Send Email to Caller**
- To: Caller email address.
- Subject: Incident created successfully.
- Body: Confirmation that the incident has been created.

## 4. Expected Output

When a P4 incident is created:

1. The incident is automatically assigned to the Datacenter Engineering group.
2. An email notification is sent to the assignment group.
3. A confirmation email is sent to the caller.
4. Both email notifications are visible in the email logs.

## 5. Testing

- Create a new incident with Priority = P4 (Low).
- Verify the Assignment Group is Datacenter Engineering.
- Check the email logs for the assignment group notification.
- Check the email logs for the caller notification.

## 6. Screenshots

The following screenshots demonstrate the flow configuration and its execution result:

- <img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/69e2da76-7b40-4fee-abb8-28c85171f184" />


## 7. Tools Used

- ServiceNow
- Flow Designer
- Incident Management
- Send Email Action

## 8. Conclusion

Successfully configured a ServiceNow Flow Designer workflow to automatically assign P4 incidents to the Datacenter Engineering group and notify both the assignment group and caller through email.
