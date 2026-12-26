# ServiceNow – Employee Onboarding Automation Using For Each Loop

## Project Overview

This hands-on demonstrates how to automate employee onboarding tasks using **ServiceNow Flow Designer** and a **For Each** loop.

When an employee submits one onboarding request, the flow automatically creates three separate Service Catalog Tasks (SCTASKs) under the same Requested Item (RITM).

The tasks include:
1. Laptop
2. Email Account
3. VPN Access

Instead of manually creating three tasks, the flow uses records from a custom Employee Onboarding table and processes them automatically.

## Requirement

For one employee onboarding request, the system should automatically create:

- One Laptop task
- One Email Account task
- One VPN Access task

**Expected Result:** One RITM with three SCTASKs linked to it.

## Tools and Technologies Used

- ServiceNow Flow Designer
- Service Catalog
- Custom Table – Employee Onboarding
- Look Up Records
- For Each Loop
- Create Catalog Task

## Implementation Steps

### 1. Create a Custom Table

Created a custom table called **Employee Onboarding**.

Added the onboarding requirements as individual records:

| Record | Requirement |
|---|---|
| 1 | Laptop |
| 2 | Email Account |
| 3 | VPN Access |

These records are used by the flow to identify which tasks need to be created.

### 2. Configure Service Catalog Trigger

- Created a flow in Flow Designer.
- Configured the Service Catalog trigger.
- The flow starts when an employee submits an onboarding request.

### 3. Look Up Records

Added the **Look Up Records** action.

- Selected the custom Employee Onboarding table.
- Retrieved the onboarding requirement records.
- The action fetches the three records: Laptop, Email Account, and VPN Access.

### 4. Configure For Each Loop

Added a **For Each** loop.

- Selected the records returned by the Look Up Records action.
- The loop processes each record one by one.
- It repeats the Create Catalog Task action for every record.

### 5. Create Catalog Task

Inside the For Each loop, added the **Create Catalog Task** action.

For each onboarding record, the flow automatically creates a separate SCTASK.

| For Each Iteration | Catalog Task Created |
|---|---|
| First Record | Laptop Task |
| Second Record | Email Account Task |
| Third Record | VPN Access Task |

Each task is assigned to its respective assignment group.

The RITM is linked to all three SCTASKs.

## Expected Workflow

1. Employee submits an onboarding request.
2. Service Catalog trigger starts the flow.
3. Look Up Records retrieves the three onboarding records from the custom table.
4. For Each loop processes the records one by one.
5. Create Catalog Task creates an SCTASK for each record.
6. All three SCTASKs are linked to the same RITM.

## Expected Output

For one employee onboarding request:

| Requested Item | Catalog Task |
|---|---|
| RITM001 | Laptop SCTASK |
| RITM001 | Email Account SCTASK |
| RITM001 | VPN Access SCTASK |

**Result:** Three SCTASKs are automatically created under one RITM instead of creating multiple Requested Items.

## Key Learnings

- Creating and using a custom table in ServiceNow.
- Configuring a Service Catalog trigger in Flow Designer.
- Retrieving multiple records using Look Up Records.
- Using For Each to process multiple records.
- Automatically creating Catalog Tasks using Create Catalog Task.
- Linking multiple SCTASKs to a single RITM.
- Understanding how loops help automate repetitive tasks.

## Conclusion

Successfully implemented an Employee Onboarding automation flow using ServiceNow Flow Designer.

By using the Look Up Records action and For Each loop, multiple onboarding tasks can be created automatically under one Requested Item.

This reduces manual task creation and makes the employee onboarding process more efficient.
