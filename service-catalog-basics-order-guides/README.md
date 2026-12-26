# Service Catalog Basics & Order Guides

## Objective
- Created a Catalog Item with 2 variables.
- Built a Flow Designer flow with Approval and Catalog Task.
- Assigned the task to the Hardware Group.
- Bundled 2 Catalog Items into an Order Guide.

## Workflow Diagram
<img width="520" height="134" alt="image" src="https://github.com/user-attachments/assets/c3cd8c37-97d6-49da-8473-a2bfcaf29ae6" />

## Flow Execution
1. Trigger: Service Catalog Request.
2. Ask for Approval (RITM).
3. If Approved – Create Catalog Task and assign it to Hardware Group.
4. If Rejected – Update RITM state to Incomplete.

## Output Screenshots

<img width="563" height="125" alt="image" src="https://github.com/user-attachments/assets/1f4ba055-82c6-47e0-9ce2-3cad9bb776f0" />

## Mistakes & Learnings
1. **Catalog Task Not Created:** Corrected the fulfillment flow configuration.
2. **VPN Flow Not Working:** Selected the correct flow in the VPN Access Catalog Item.
3. **Naming Confusion:** Used clear and consistent names for catalog items and flows.

## Outcome
Successfully practiced Catalog Items, Order Guides, Approvals, and Catalog Tasks using Flow Designer.
