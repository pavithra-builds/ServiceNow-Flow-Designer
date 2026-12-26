# ServiceNow Hands-On: Subflow with Approval for Change Request

## 1. Objective

The objective of this hands-on exercise is to create a reusable subflow for Change Request approval and call that subflow from a main flow using ServiceNow Flow Designer.

This automation helps manage the approval process and update the Change Request record based on the approval result.

## 2. Workflow Diagram

The following diagram illustrates the complete workflow, including the Request Approval subflow and the main flow that calls the subflow.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/33061503-a66e-4089-83f6-7d051fb3405c" />


## 3. Part 1: Create a Subflow – Request Approval

Create a subflow named **Request Approval** in ServiceNow Flow Designer.

### Step 1: Add Inputs and Outputs

Configure the following inputs and output:

- `record`
- `approver`
- `approval_state`

### Step 2: Add Ask For Approval Action

Add the **Ask For Approval** action.

Configure the following:

- Record = `record`
- Approval Rule = Anyone approves

### Step 3: Add Send Email Action

Add the **Send Email** action to notify the approver.

Configure the following:

- To = `approver`
- Email content = Mention the record.

### Step 4: Assign Subflow Outputs

Add the output assignment.

Configure:

- `approval_state` = Approval State

This passes the approval result from the subflow to the main flow.

### Step 5: Save and Publish

- Save the subflow.
- Publish the subflow.
- Verify that the subflow status is **Published**.

## 4. Part 2: Create a Flow – Call it from Flow

Create a main flow to trigger the approval subflow when a Change Request is created.

### Step 1: Configure Trigger

Select the trigger:

- Trigger = Change Request Created

### Step 2: Call the Subflow

Add the **Request Approval** subflow to the main flow.

Configure the following:

- Select the Change Request record.
- Select the approver.

### Step 3: Add If Condition

Add an **If** condition to check the approval result.

Configure:

- `approval_state` is `approved`.

### Step 4: Update Change Request Record

Under the approved condition, add the **Update Change Request Record** action.

Configure:

- Work notes = `Approved`

### Step 5: Save and Activate

- Save the flow.
- Activate the flow.
- Verify that the flow status is **Active**.

### Step 6: Test the Flow

- Create a new Change Request.
- Select the approver.
- Submit the request.
- Check the flow execution details under **Executions**.
- Verify that the approval result is passed correctly and the work notes are updated.

## 5. Expected Workflow

### Part 1 – Subflow: Request Approval

1. Add Inputs and Outputs.
2. Ask For Approval.
3. Send Email.
4. Assign Subflow Outputs.
5. Save and Publish.

### Part 2 – Flow: Call it from Flow

1. Trigger – Change Request Created.
2. Call Subflow – Request Approval.
3. Check If approval_state is approved.
4. Update Change Request Record – Work notes = Approved.
5. Save and Activate.
6. Test the Flow and check Executions.

## 6. Expected Outcome

- The Request Approval subflow is successfully created and published.
- The main flow triggers when a new Change Request is created.
- The main flow calls the Request Approval subflow.
- The approval result is returned through the subflow output.
- When the approval state is approved, the Change Request work notes are updated to **Approved**.
- The flow is successfully activated and tested.

## 7. Conclusion

Successfully created a reusable approval subflow and integrated it with a main flow using ServiceNow Flow Designer.

This hands-on exercise demonstrates how subflows can be reused in flow automation to simplify approval management and automate Change Request updates.
