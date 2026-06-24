# Industry Router

Use this file before writing the PRD. Its job is to select the correct industry PRD norm.

## Routing Rule

Pick one primary norm. Add overlays only when they materially change requirements.

| Primary norm | Route here when | Norm file |
|---|---|---|
| Education | Learners, teachers, schools, courses, tutoring, training, or learning outcomes are central | `education-prd.md` |
| Career-tech | Job seekers, students entering work, resumes, interviews, recruiting, career services, or employability are central | `career-tech-prd.md` |
| SaaS / internal tools | Teams, companies, employees, admins, or enterprise workflows are central | `saas-internal-prd.md` |
| Healthcare | Health data, patients, clinicians, wellness claims, care delivery, triage, or treatment support are central | `healthcare-prd.md` |
| Fintech | Money, credit, banking, insurance, investing, financial advice, identity, or payments are central | `fintech-prd.md` |
| Ecommerce / marketplace | Buying, selling, listings, catalog, checkout, supply-demand matching, fulfillment, or disputes are central | `commerce-marketplace-prd.md` |
| AI product | AI generation, recommendations, agents, classifiers, or automation are the product's core value | `ai-product-prd.md` |

## Overlay Selection

- If AI is an important capability inside another regulated or trust-sensitive industry, use the non-AI industry as primary and apply AI sections from `ai-product-prd.md`.
- If education and career-tech both apply, choose career-tech when the outcome is employment, resume quality, job matching, interview readiness, or recruiting.
- If SaaS and internal tools both apply, use `saas-internal-prd.md` and emphasize buyer/admin/end-user roles for SaaS or operator workflow for internal tools.
- If ecommerce and marketplace both apply, use `commerce-marketplace-prd.md` and include both sides only for true marketplaces.

## Confidence Handling

- High confidence: one industry clearly dominates user, buyer, risk, and workflow.
- Medium confidence: two industries apply; choose a primary norm and name the overlay.
- Low confidence: ask clarifying questions if classification would change requirements. Otherwise proceed with a conservative fallback and mark assumptions.

## Do Not

- Do not write a generic PRD and add a small "industry considerations" section at the end.
- Do not include sections from every industry.
- Do not classify by buzzwords alone. Classify by user, workflow, data sensitivity, buyer, and risk.
