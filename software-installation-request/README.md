# Software Installation Request – Service Catalog in ServiceNow

## 1. Project Overview

**Topic:** Service Catalog Item + Flow Designer + Approval + Catalog Task

### Business Requirement

An employee requests software through the Service Catalog. The approval process should depend on the selected software.

- **MS Office:** No approval required. Automatically create a Catalog Task (SCTASK).
- **Adobe Photoshop:** Manager approval is required. If approved, create a Catalog Task.
- **Rejected:** Update the Requested Item (RITM) to Closed Incomplete.
- **SCTASK Closed Complete:** Automatically update the RITM to Closed Complete.
- **REQ:** Closes when all associated RITMs are completed, if configured.

## 2. Catalog Item Configuration

**Catalog Item Name:** Software Installation Request

### Variables Created

| Variable Name | Type | Options |
|---|---|---|
| Employee Name | Single Line Text | Employee name |
| Software Name | Select Box | MS Office, Adobe Photoshop |
| Business Justification | Multi Line Text | Employee justification |

A None option was added to the Software Name variable to prevent MS Office from being selected automatically.

## 3. Flow Designer Configuration

**Flow Name:** Software Installation Request Flow

### Flow Logic

1. **Trigger:** When a Software Installation Request is submitted.
2. **IF – Software Name = MS Office**
   - No approval required.
   - Create a Catalog Task (SCTASK).
3. **ELSE IF – Software Name = Adobe Photoshop**
   - Send an approval request.
   - If Approved → Create a Catalog Task (SCTASK).
   - If Rejected → Update RITM to Closed Incomplete.
4. **Wait for Catalog Task Completion**
   - Wait until the SCTASK is Closed Complete.
5. **Update Requested Item**
   - Update RITM State to Closed Complete.

### Expected Workflow

- MS Office → Create SCTASK directly.
- Adobe Photoshop → Approval → Create SCTASK if approved.
- Adobe Photoshop → Rejected → RITM Closed Incomplete.
- SCTASK Closed Complete → RITM Closed Complete.

## 4. Mistakes & Learnings

| Mistakes | Learnings / Fixes |
|---|---|
| MS Office selected automatically | Added a None option |
| Adobe Photoshop option not displaying | Corrected Question Choices |
| ELSE placed under the wrong IF | Understood nested IF/ELSE logic |
| RITM remained Open after SCTASK closure | Learned Wait and Update Record actions |
| Incorrect data pill used in Wait field | Corrected the data pill and configured the condition to evaluate as True |

## 5. Key Concepts Practiced

- Service Catalog Item Creation
- Catalog Variables and Question Choices
- Flow Designer Triggers
- IF / ELSE IF Conditions
- Approval Actions
- Create Catalog Task
- Wait for Condition
- Update Record
- RITM and REQ Lifecycle Management

## 6. Expected Output

1. **MS Office Request:** SCTASK is created without approval.
2. **Adobe Photoshop Request:** Approval is requested before SCTASK creation.
3. **Rejected Request:** RITM moves to Closed Incomplete.
4. **Completed Task:** RITM moves to Closed Complete after SCTASK completion.
5. **Request Closure:** REQ closes when all associated RITMs are completed, if configured.

## 7. Conclusion

Successfully practiced creating a Software Installation Request catalog item and designing conditional approval and fulfillment logic using ServiceNow Flow Designer. Learned how to handle approvals, create catalog tasks, wait for task completion, and update RITM states.
