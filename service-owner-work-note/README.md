# Service Owner Work Note in ServiceNow

## 1. Project Overview

This hands-on project demonstrates how to use **ServiceNow Workflow Studio** to automatically add the Service Owner's name to the Incident Work notes field when a Priority 2 (High) Incident is created.

The flow checks whether a service is selected in the Incident record. If a service is selected, it looks up the corresponding service record and retrieves the Service Owner's name.

If no service is selected, the flow updates the Incident Work notes with **"No service selected"**.

## 2. Business Requirement

When a Priority 2 (High) Incident is created:

- If a service is selected, retrieve the Service Owner's name from the corresponding service record and add it to the Incident Work notes.
- If no service is selected, update the Incident Work notes with "No service selected".

## 3. Flow Configuration

| Configuration | Details |
|---|---|
| Flow Name | Service owner Work Note |
| Application | Global |
| Trigger | Record Created |
| Table | Incident |
| Condition | Priority is 2 - High |

## 4. Steps Performed

### Step 1: Configure the Trigger

Created a flow in Workflow Studio with a **Record Created** trigger.

Configured the condition:

- Table: Incident
- Priority: 2 - High

The flow runs automatically whenever a new Priority 2 (High) Incident is created.

### Step 2: Add an If Condition

Added an If condition to check whether the Service field in the Incident record is not empty.

**Condition:**

Service is not empty.

### Step 3: Look Up Service Record

If the Service field is not empty, the flow executes the **Look Up Record** action.

- Table: CMDB Service
- Condition: Sys ID is equal to the Service reference from the Trigger Incident Record.

This retrieves the corresponding service record.

### Step 4: Update Incident Record

After retrieving the service record, added an **Update Record** action.

Updated the Incident record's Work notes field with the Service Owner's name from the looked-up service record.

### Step 5: Configure the Else Condition

If the Service field is empty, the Else branch executes.

Added another **Update Record** action to update the Incident Work notes field with:

`No service selected`

## 5. Workflow Logic

```text
Incident Created
(Priority = 2 - High)
         |
         v
 Is Service not empty?
       /       \
     Yes        No
      |          |
      v          v
 Look Up      Update Incident
 Service      Work notes:
 Record       No service selected
      |
      v
 Update Incident
 Work notes with
 Service Owner name
```

## 6. Why Use Update Record?

The flow runs automatically when a new Incident is created.

The **Update Record** action is used to write the retrieved Service Owner's name into the Incident Work notes field.

If no service is selected, the Update Record action writes "No service selected" into the Work notes field.

## 7. Expected Result

**Scenario 1: Service Selected**

When a Priority 2 Incident is created with a service selected, the flow looks up the service record and adds the Service Owner's name to the Incident Work notes.

**Scenario 2: No Service Selected**

When a Priority 2 Incident is created without selecting a service, the flow updates the Work notes with:

`No service selected`

## 8. Screenshot

The following screenshot shows the flow configuration in ServiceNow Workflow Studio.

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/97d6f135-e4df-4e20-a80a-10fb2ca2f189" />


## 9. Concepts Practiced

- ServiceNow Workflow Studio
- Record Created Trigger
- If / Else Conditions
- Look Up Record Action
- Update Record Action
- CMDB Service Table
- Reference Fields and Sys ID
- Incident Work notes

## 10. Conclusion

Successfully designed a ServiceNow flow to retrieve the Service Owner's name from the CMDB Service table and update the Incident Work notes automatically.

The flow also handles incidents without a selected service using an Else condition.
