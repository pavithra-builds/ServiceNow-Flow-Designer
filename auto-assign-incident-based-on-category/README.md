# Auto Assign Incident to Group Based on Category

## 1. Project Overview

This project demonstrates automatic assignment of P2 (Medium Priority) incidents to the appropriate assignment group based on the incident category using ServiceNow Flow Designer.

## 2. Business Requirement

When a new P2 incident is created:

- If Category = Software, assign the incident to the Software group.
- Else If Category = Database, assign the incident to the Database group.
- Else, execute the default action and add the current assignment group name to Work Notes.

## 3. Flow Designer Configuration

**Flow Name:** Auto Assign to Group Based on Category

**Trigger:**
- Trigger: Record Created
- Table: Incident
- Condition: Priority is 2 - Medium

**Flow Logic:**

### IF – Software
- Condition: Category is Software.
- Action: Update Incident Record.
- Set Assignment Group to Software.

### ELSE IF – Database
- Condition: Category is Database.
- Action: Update Incident Record.
- Set Assignment Group to Database.

### ELSE – Default Action
- Execute the default action.
- Add the current Assignment Group name to Work Notes.

## 4. Expected Output

- Software incidents are assigned to the Software group.
- Database incidents are assigned to the Database group.
- Other category incidents execute the default action and display the current assignment group name in Work Notes.

## 5. Testing

1. Create a P2 incident with Category = Software.
2. Verify assignment to the Software group.
3. Create a P2 incident with Category = Database.
4. Verify assignment to the Database group.
5. Create a P2 incident with another category.
6. Verify the default action and Work Notes.

## 6. Tools Used

- ServiceNow
- Flow Designer
- Incident Management
- Conditional Flow Logic
- Update Record Action

## 7. Conclusion

Successfully practiced conditional branching in ServiceNow Flow Designer to automatically assign incidents based on category and handle other categories using the ELSE branch.
