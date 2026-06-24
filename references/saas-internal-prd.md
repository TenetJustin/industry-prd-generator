# SaaS and Internal Tools PRD Norm

Use this norm when teams, companies, employees, admins, operators, or enterprise workflows are central.

## Required Structure

1. Product / Feature Name
2. Industry Classification
3. Business Workflow Problem
4. Personas and Permission Model
5. Current Workflow and Target Workflow
6. Functional Requirements
7. Admin, Configuration, and Integration Requirements
8. Data, Reporting, and Audit Requirements
9. Edge Cases and Operational Exceptions
10. Success Metrics
11. Rollout, Migration, and Change Management
12. Risks and Dependencies
13. MVP Scope and Phasing
14. Assumptions and Validation Debt
15. Open Questions

## Required Emphasis

- Separate buyer, admin, manager, operator, and end-user roles when relevant.
- Define workflow states, approvals, permissions, exceptions, notifications, and handoffs.
- Include auditability, reporting, data import/export, integrations, and fallback process only when scope supports them.
- For internal tools, describe the before/after operational flow.

## Requirement Tables

Use tables for:

- Roles and permissions: role, allowed actions, restricted actions, audit need.
- Workflow requirements: state, trigger, system behavior, exception, owner.
- Functional requirements: requirement, business value, acceptance criteria, priority.

## Metrics

Use candidate metrics such as time-to-value, task completion, processing time, error rate, SLA adherence, seat adoption, workflow throughput, and support tickets.

## Do Not

- Do not add billing, enterprise SSO, or integrations unless justified by the product stage.
- Do not assume every user is an admin.
- Do not ignore rollout, training, migration, or ownership for workplace software.
