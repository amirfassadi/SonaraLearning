# SonaraLearning

A music learning and practice-management platform, initially focused on classical guitar.

## Product documents

The English documents are the primary working references for product and engineering reviews. Persian documents are maintained as companion versions.

- [Product and MVP Definition (English)](docs/product/MVP-DEFINITION.en.md)
- [تعریف محصول و محدوده MVP (فارسی)](docs/product/MVP-DEFINITION.fa.md)
- [Functional Requirements and Acceptance Criteria (English)](docs/product/FUNCTIONAL-REQUIREMENTS.en.md)
- [نیازمندی‌های عملکردی و معیارهای پذیرش (فارسی)](docs/product/FUNCTIONAL-REQUIREMENTS.fa.md)
- [Claude Review Brief (English)](docs/product/CLAUDE-REVIEW-BRIEF.en.md)
- [درخواست بازبینی Claude (فارسی)](docs/product/CLAUDE-REVIEW-BRIEF.fa.md)

## Current product baseline

- Initial instrument: classical guitar.
- Initial market: Iran.
- Initial MVP and pilot audience: adults only (18+ product-policy threshold; legal validation remains required).
- Platforms: Android app and responsive Web application.
- Interface: Persian by default, multilingual from day one, with RTL/LTR support.
- Notation: standard notation required; TAB optional per content item.
- Account ownership: email verification; no mobile OTP login in this MVP.
- Assigned-practice reports: visible to the assigning teacher by default, with clear notice to the student.
- Student audio/video recording and submission: out of MVP.
- Infrastructure: core service must remain practically accessible to users in Iran and avoid mandatory foreign runtime dependencies.

## Repository status

This repository contains product documents and planning artifacts. These documents do not authorize implementation beyond the explicitly approved scope. Open decisions and recommendations are labelled separately from confirmed product decisions.

SonaraLearning is an independent product and repository within the Sonara ecosystem. SonaraAudioEngine and SonaraVocalRemover remain independent projects and are not mandatory MVP dependencies.
