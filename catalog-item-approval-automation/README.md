# Catalog Item Approval Automation

## Overview

This hands-on demonstrates how to automate software approval requests using ServiceNow Flow Designer.

A catalog item was created for new hires to request software. Based on the approval decision, the flow automatically updates the Requested Item (RITM) state.

## 1. Catalog Item

Created a catalog item named **Software for New Hire**.

### Variables Added
- **Software Name:** Name of the software requested.
- **Justification:** Reason for requesting the software.

## 2. Flow Designer Configuration

Created a flow to manage the approval process.

### Trigger
- Service Catalog – Catalog Item Requested.

### Action: Ask for Approval
- **Record:** Requested Item (RITM).
- **Approver:** Abraham Lincoln.
- **Approval Rules:**
  - Anyone Approves.
  - Anyone Rejects.

## 3. If / Else If Logic

Configured conditional logic based on the approval result.

### If – Approved
- Update Record: Requested Item (RITM).
- State: Closed Complete.

### Else If – Rejected
- Update Record: Requested Item (RITM).
- State: Closed Incomplete.

## 4. Issue and Resolution

### Issue
Initially, both If and Else If conditions evaluated to False, even when the approval was rejected.

### Root Cause
The rejection rule was missing from the **Ask for Approval** action.

### Resolution
- Added the missing rejection rule.
- Executed the flow again.
- Verified the approval result and RITM state.

### Result
The RITM successfully changed to **Closed Incomplete** when the request was rejected.

## 5. Key Learnings

- Learned how to create and configure catalog items.
- Understood how the Ask for Approval action manages approval requests.
- Learned how to use If / Else If conditions to handle approval outcomes.
- Understood how to update RITM states automatically based on approval decisions.
- Learned to troubleshoot flow issues using Execution Details.

## 6. Expected Workflow

```text
Software for New Hire
          |
          v
   Catalog Request
          |
          v
    Ask for Approval
          |
          v
    Approval Decision
       /       \
      /         \
  Approved     Rejected
     |             |
     v             v
  RITM Closed   RITM Closed
   Complete     Incomplete
```

## 7. Technologies Used

- ServiceNow
- Service Catalog
- Flow Designer
- Ask for Approval
- Requested Item (RITM)
- If / Else If Conditions

## Conclusion

Successfully implemented a catalog item approval automation in ServiceNow Flow Designer. The flow handles both approval and rejection scenarios and automatically updates the Requested Item state based on the approval decision.
