# Healthcare PRD Norm

Use this norm when health data, patients, clinicians, care delivery, wellness claims, triage, diagnosis, treatment support, or clinical workflows are central.

## Required Structure

1. Product / Feature Name
2. Industry Classification
3. Health Context and User Problem
4. Patient / Clinician / Care Team Personas
5. Intended Use and Non-Clinical Boundaries
6. User Journey and Escalation Paths
7. Functional Requirements
8. Data, Consent, and Privacy Requirements
9. Safety, Review, and Audit Requirements
10. Risk Controls and Failure Modes
11. Success Metrics
12. MVP Scope and Qualified Review Needs
13. Assumptions and Validation Debt
14. Open Questions

## Required Emphasis

- Define intended use and explicitly state what the product does not diagnose, treat, or decide unless verified by the user.
- Include consent, data minimization, access control, audit trail, escalation, and human review.
- Treat patient safety, clinical accuracy, and sensitive data as first-class requirements.
- Mark legal, regulatory, and clinical review as required when relevant.

## Requirement Tables

Use tables for:

- Safety-critical flows: scenario, risk, mitigation, escalation, owner.
- Data requirements: data type, source, sensitivity, retention, access.
- Functional requirements: requirement, safety consideration, acceptance criteria, priority.

## Metrics

Use candidate metrics such as safe task completion, documentation accuracy, time to escalation, clinician review rate, patient satisfaction, error severity, and support burden. Do not invent clinical outcome claims.

## Do Not

- Do not claim HIPAA, FDA, MDR, or local legal compliance unless supplied and verified.
- Do not give medical advice.
- Do not hide uncertainty in health-related recommendations.
- Do not remove qualified human review from high-risk flows.
