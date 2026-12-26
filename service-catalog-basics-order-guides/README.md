# Service Catalog Basics & Order Guides

## Objective
- Created a Catalog Item with 2 variables.
- Built a Flow Designer flow with Approval and Catalog Task.
- Assigned the task to the Hardware Group.
- Bundled 2 Catalog Items into an Order Guide.

## Workflow Diagram
```mermaid
flowchart TD
    A([Service Catalog Request]) --> B[Ask for Approval on RITM]
    B --> C{Approved?}
    C -- Yes --> D[Create Catalog Task<br/>Assign to Hardware group]
    C -- No --> E[Update RITM state to<br/>Closed Incomplete]
```
## Flow Execution
1. Trigger: Service Catalog Request.
2. Ask for Approval (RITM).
3. If Approved – Create Catalog Task and assign it to Hardware Group.
4. If Rejected – Update RITM state to Incomplete.

## Output Screenshots


## Mistakes & Learnings
1. **Catalog Task Not Created:** Corrected the fulfillment flow configuration.
2. **VPN Flow Not Working:** Selected the correct flow in the VPN Access Catalog Item.
3. **Naming Confusion:** Used clear and consistent names for catalog items and flows.

## Outcome
Successfully practiced Catalog Items, Order Guides, Approvals, and Catalog Tasks using Flow Designer.
