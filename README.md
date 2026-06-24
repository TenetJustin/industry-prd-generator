# Industry PRD Generator

`industry-prd-generator` is a Codex Skill for creating Product Requirements Documents (PRDs) by first classifying the product's industry, then applying that industry's specific PRD writing norm.

It is designed for product builders, founders, product managers, students, and AI agents who need structured PRDs that reflect the real differences between industries instead of applying one generic PRD template everywhere.

## What It Does

This Skill follows a routed workflow:

1. Classify the product or feature by industry.
2. Select the matching PRD norm.
3. Generate a PRD using that industry's structure, priorities, risk model, and metrics.
4. Mark assumptions, validation debt, and unsupported claims clearly.

The key idea is:

> A healthcare PRD, education PRD, fintech PRD, career-tech PRD, and ecommerce PRD should not all use the same structure.

## Supported Industry Norms

Current v0.2 norms include:

- Education
- Career-tech
- SaaS / B2B / internal tools
- Healthcare
- Fintech
- Ecommerce / marketplace
- AI products

AI can also be used as an overlay. For example, an AI resume product should route primarily to career-tech, then apply AI-specific trust and review requirements.

## Example Prompts

```text
Use $industry-prd-generator to create a PRD for an AI career-tech product that helps students adapt resumes to job descriptions.
```

```text
Use $industry-prd-generator to write a PRD for a tutoring app that helps middle-school students practice algebra and lets teachers review progress.
```

```text
Use $industry-prd-generator to generate a PRD for a fintech app that helps freelancers track invoices and payment risk.
```

## How It Works

The main Skill file defines the routing workflow:

- `SKILL.md`

The industry router chooses the correct PRD norm:

- `references/industry-router.md`

Each industry has its own PRD writing standard:

- `references/education-prd.md`
- `references/career-tech-prd.md`
- `references/saas-internal-prd.md`
- `references/healthcare-prd.md`
- `references/fintech-prd.md`
- `references/commerce-marketplace-prd.md`
- `references/ai-product-prd.md`

A fallback shell exists only when no industry norm fits:

- `assets/fallback-prd-shell.md`

## What It Avoids

This Skill should not:

- Use one universal PRD structure for every industry.
- Invent market size, user research, revenue, conversion, retention, partnerships, regulations, or technical feasibility.
- Claim legal, medical, financial, or regulatory compliance.
- Promise guaranteed learning, health, financial, hiring, or business outcomes.
- Hide uncertainty when the input is incomplete.

## Status

Current status: `v0.2 candidate`

The Skill is usable, but the industry norms should still be validated against real PRD tasks. Feedback from actual PRD generation examples should be used to refine routing rules, required sections, metrics, and risk handling.

## Suggested Validation

Test the Skill with real prompts from different industries:

- One education product
- One career-tech product
- One SaaS or internal tool
- One regulated product such as healthcare or fintech
- One AI-heavy product

For each output, check:

- Did it choose the right primary industry?
- Did it use that industry's PRD norm instead of a generic template?
- Did it include the right risks and metrics?
- Did it avoid unsupported claims?
- Was the PRD usable by product, design, and engineering collaborators?

## License

No license has been selected yet. Add a license before publishing publicly if you want others to reuse, modify, or redistribute this Skill.
