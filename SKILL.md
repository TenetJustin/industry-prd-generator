---
name: industry-prd-generator
description: Generate Product Requirements Documents (PRDs) by first classifying the product's industry, then applying that industry's specific PRD writing standard. Use when the user asks for a PRD, product requirements, feature specification, MVP requirements, or product planning document for industries such as education, career-tech, SaaS/B2B, healthcare, fintech, ecommerce, marketplace, AI products, consumer apps, or internal tools. Do not use for pure business plans, marketing copy, technical architecture only, legal/compliance advice only, or generic brainstorming without a PRD deliverable.
---

# Industry PRD Generator

## Purpose

Create PRDs through a two-step routing workflow:

1. Classify the product into a primary industry.
2. Load and follow the PRD writing norm for that industry.

Do not write every PRD with one universal structure. Different industries require different emphasis, section order, risk treatment, user modeling, metrics, and evidence standards.

## Required Inputs

Proceed with best judgment when inputs are partial, but mark assumptions.

- Product idea, feature, workflow, or user problem.
- Target industry, or enough context to infer one.
- Target user, buyer, or operator.
- Product stage: concept, MVP, beta, existing product, enterprise rollout, or unknown.
- Constraints: geography, data sensitivity, platform, timeline, team, compliance, monetization, or technical boundaries when provided.

## Workflow

1. Classify the industry.
   - Read `references/industry-router.md`.
   - Choose one primary PRD norm.
   - Choose secondary overlays only when they materially change the PRD. Example: "AI + healthcare" should use the healthcare norm with the AI overlay.
   - If confidence is low, state the tentative classification and continue with a conservative norm.

2. Load the selected norm.
   - Education: `references/education-prd.md`
   - Career-tech: `references/career-tech-prd.md`
   - SaaS / B2B / internal tools: `references/saas-internal-prd.md`
   - Healthcare: `references/healthcare-prd.md`
   - Fintech: `references/fintech-prd.md`
   - Ecommerce / marketplace: `references/commerce-marketplace-prd.md`
   - AI as primary product layer or major capability: `references/ai-product-prd.md`
   - If no norm fits, use `assets/fallback-prd-shell.md` and clearly label the gap.

3. Generate the PRD according to the selected norm.
   - Follow that norm's section order, required tables, metrics, and risk handling.
   - Add a short "Industry Classification" block at the top showing the selected norm and overlays.
   - Do not merge all possible industry sections into one large generic PRD.

4. Preserve evidence boundaries.
   - Do not invent market size, conversion rates, revenue, retention, regulations, integrations, user interviews, certifications, partnerships, or technical feasibility.
   - Label unsupported items as assumptions, hypotheses, or validation debt.
   - For regulated or high-risk industries, say "requires qualified review" instead of asserting compliance.

5. Handle missing information.
   - If the industry is missing but inferable, proceed with the inferred norm and mark confidence.
   - If the product idea is too vague to classify, ask up to five intake questions and provide only a brief PRD skeleton.
   - If the user asks for multiple unrelated industries in one PRD, split into separate PRDs or ask which industry should be primary.

## Output Rules

- Start with the PRD itself, not an explanation of the process.
- Match the user's language.
- Use the selected industry's PRD norm as the source of structure.
- Include only sections that the norm requires or that the user's context justifies.
- Include "Assumptions and Validation Debt" in every PRD.
- Include "Open Questions" only for decisions that materially affect product direction.

## Invalid or Out-of-Scope Behavior

- For business plans, pitch decks, or marketing pages, state that the skill is scoped to PRDs and offer a PRD-oriented version.
- For pure technical architecture requests, provide a requirements-to-architecture handoff only if PRD framing is useful.
- For regulated industries, do not provide legal, medical, financial, or compliance advice.
- For unsafe, deceptive, discriminatory, or surveillance-heavy products, refuse or redesign toward a safer scope.

## Acceptance Criteria

A good output:

- Shows the selected industry norm and any overlays.
- Uses an industry-specific structure, not the fallback shell unless no norm fits.
- Prioritizes the decision areas that matter in that industry.
- Separates facts, assumptions, hypotheses, and validation debt.
- Includes actionable requirements with priorities or phases.
- Avoids invented evidence, metrics, regulations, partnerships, or capabilities.

## Validation Debt

This v0.2 skill now supports routed industry-specific PRD norms. The norms are still hypotheses until tested against real PRD tasks from each industry.
