# Claude Review Brief — SonaraLearning MVP v0.2

Repository: https://github.com/amirfassadi/SonaraLearning
Clone: `git clone https://github.com/amirfassadi/SonaraLearning.git`

## Documents to review
1. `README.md`
2. `docs/product/MVP-DEFINITION.en.md` — primary product baseline
3. `docs/product/MVP-DEFINITION.fa.md` — Persian companion
4. `docs/product/FUNCTIONAL-REQUIREMENTS.en.md` — proposed functional requirements and acceptance criteria
5. `docs/product/FUNCTIONAL-REQUIREMENTS.fa.md` — Persian companion
6. This brief: `docs/product/CLAUDE-REVIEW-BRIEF.en.md`

## Purpose
Review whether the revised adult-only MVP definition and functional requirements are coherent, buildable, testable, and sufficiently complete to proceed to technical architecture and implementation planning.

## Confirmed product decisions — do not silently change
- Initial market: Iran.
- Initial instrument: classical guitar only.
- MVP and initial pilot are adults-only. The operational product threshold is proposed as 18+, subject to legal validation.
- Platforms: Android application + responsive Web application.
- Persian is the default interface language; multilingual foundation from day one; RTL/LTR support.
- Standard notation is required; TAB is optional per content item.
- Email ownership verification is required. Mobile OTP login is out of MVP.
- Reports for assigned practice are visible to the assigning teacher by default, with clear notice to the student.
- Student audio/video recording, upload, or submission is out of MVP.
- Core service must be accessible to users in Iran and must not assume mandatory foreign runtime dependencies.
- SonaraLearning is an independent product/repository. SonaraAudioEngine and SonaraVocalRemover remain independent and are not mandatory MVP dependencies.
- Completion, Self-assessment, Teacher Feedback, and Automatic Assessment must remain distinct.
- Automatic pitch/timing assessment and live audio analysis are explicitly out of MVP.

## Review rules
1. Separate confirmed decisions, assumptions, proposals, and open decisions.
2. Do not expand scope by silently promoting recommendations to requirements.
3. Identify contradictions between the product definition and functional requirements.
4. Treat legal questions as risks requiring qualified review; do not present legal conclusions.
5. Evaluate the adult-only gate and whether the 18+ operational threshold is sufficiently specified.
6. Assess Iran accessibility, email deliverability, hosting, offline behavior, and third-party runtime dependencies.
7. Review the notation approach against real classical-guitar requirements and Android/Web devices.
8. Review authorization across multiple teachers, record-level sharing, relationship termination, offline pending records, and support access.
9. Check immutable content versions and rights-related blocking behavior.
10. Do not implement or modify repository files.

## Required review output
1. Executive summary and readiness verdict.
2. Blockers and high-severity issues with document/section references.
3. Contradictions and missing requirements.
4. Acceptance-criteria gaps, ambiguities, and edge cases.
5. Privacy and authorization review.
6. Adult-only pilot and age-policy review.
7. Iran-accessibility, offline, email, and operational risks.
8. Classical-guitar notation and content-rights review.
9. Scope review: keep in 1a, move to 1b, or defer.
10. Open product-owner questions, prioritized by whether they block architecture or implementation.
11. Recommended revised MVP baseline, with confirmed decisions kept separate from recommendations.
12. A concise list of changes needed before architecture work.

Please review only. Do not create branches, commits, pull requests, issues, implementation code, or modify any file. Return the review in English.
