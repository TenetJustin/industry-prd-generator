# AI Product PRD Norm

Use this norm when AI generation, recommendations, agents, classifiers, copilots, automation, or model-assisted decisions are the product's core value. Use it as an overlay when AI is important inside another industry.

## Required Structure

1. Product / Feature Name
2. Industry Classification
3. AI User Problem and Task Boundary
4. Users, Reviewers, and Affected Parties
5. AI Capability Definition
6. Human Control and Review Workflow
7. Functional Requirements
8. Model Input, Output, and Data Requirements
9. Quality, Evaluation, and Feedback Requirements
10. Safety, Misuse, and Trust Requirements
11. Success Metrics
12. MVP Scope and Model Limitations
13. Assumptions and Validation Debt
14. Open Questions

## Required Emphasis

- Define the AI role: generator, recommender, classifier, summarizer, agent, evaluator, or assistant.
- Specify what the model can use as input and what it must not use.
- Include user review, override, edit, undo, escalation, logging, and feedback loops.
- Include uncertainty, hallucination, bias, privacy, misuse, and overreliance risks.

## Requirement Tables

Use tables for:

- AI behaviors: input, expected output, quality bar, failure mode, mitigation.
- Human controls: control point, user action, system response, audit need.
- Evaluation requirements: metric, test set/source, threshold or review method, owner.

## Metrics

Use candidate metrics such as task success, acceptance rate, edit distance, review time saved, escalation rate, severe error rate, user trust, and feedback resolution. Do not invent model benchmarks.

## Do Not

- Do not present AI output as verified fact without evidence.
- Do not remove human review from high-stakes decisions.
- Do not invent model performance, training data, certifications, or safety guarantees.
- Do not bury model limitations at the end if they affect user trust.
