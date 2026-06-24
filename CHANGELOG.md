# Changelog

## 0.1.0

- Created candidate Skill for generating industry-aware PRDs.
- Added industry classification rules, reusable PRD template, and minimum eval cases.
- Marked validation debt because rules have not yet been tested against a corpus of real PRD tasks.

## 0.2.0

- Changed the workflow from "generic PRD plus industry additions" to "classify industry, then load that industry's PRD norm".
- Replaced the unified PRD template with a fallback shell used only when no industry norm fits.
- Added separate PRD norms for education, career-tech, SaaS/internal tools, healthcare, fintech, commerce/marketplace, and AI products.
- Updated evals to check industry routing behavior.
