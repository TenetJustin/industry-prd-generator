# Fintech PRD Norm

Use this norm when money movement, banking, credit, lending, insurance, investing, financial planning, identity, payments, or financial advice are central.

## Required Structure

1. Product / Feature Name
2. Industry Classification
3. Financial User Problem
4. Customer, Operator, and Risk Personas
5. Financial Workflow and Decision Boundaries
6. Functional Requirements
7. Identity, Permission, and Risk Control Requirements
8. Transaction / Data / Audit Requirements
9. Disclosure, Review, and Support Requirements
10. Fraud, Abuse, and Failure Modes
11. Success Metrics
12. MVP Scope and Qualified Review Needs
13. Assumptions and Validation Debt
14. Open Questions

## Required Emphasis

- Define whether the product informs, recommends, executes, approves, or records financial actions.
- Include identity checks, permissioning, audit logs, dispute handling, disclosures, and fraud/risk controls when relevant.
- Separate customer, operator, support, compliance/risk reviewer, and partner roles when relevant.
- Treat regulated advice, credit, investing, insurance, and payments as high risk.

## Requirement Tables

Use tables for:

- Risk controls: risk, detection signal, mitigation, owner, review need.
- Financial actions: action, actor, authorization, audit event, failure handling.
- Functional requirements: requirement, user value, risk control, acceptance criteria, priority.

## Metrics

Use candidate metrics such as conversion, approval rate, payment success, dispute rate, fraud rate, loss rate, support volume, time to resolution, and retention. Do not invent returns or financial performance.

## Do Not

- Do not claim regulatory approval, banking partnerships, licensed status, or compliance unless provided.
- Do not give financial advice.
- Do not invent risk models, credit decisions, investment returns, or insurance coverage.
