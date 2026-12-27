# SonaraLearning — Product Definition and MVP Scope

- Document status: Product baseline for review and specification
- Version: 0.2
- Product: SonaraLearning
- Repository: `amirfassadi/SonaraLearning`
- Initial market: Iran
- Initial instrument: Classical guitar
- Initial MVP and pilot audience: Adults only
- Primary working language: English; Persian companion maintained
- Updated: 2026-12-27

> This document records approved product direction and distinguishes it from proposals and unresolved decisions. It is not a technical architecture decision record and does not authorize features outside the MVP.

## 1. Product summary

SonaraLearning is a music-learning and practice-management platform connecting students and teachers through structured learning content, assigned practice, student-reported practice records, and teacher feedback.

The first release focuses exclusively on classical guitar. The product is an independent application and repository within the Sonara ecosystem; it is not the same product as SonaraMusicPlatform.

## 2. Problem and value proposition

The MVP addresses fragmented learning materials and practice records, limited visibility into assigned work, and the lack of a consistent workflow for teachers to follow up on student practice.

The MVP provides:
- One place to discover approved learning content and assigned exercises.
- A repeatable student workflow for practising and recording activity.
- A controlled teacher–student relationship.
- Assignment, progress reporting, and teacher feedback.
- Transparent self-reported information without claiming to measure playing accuracy.

The MVP is not an automated music-performance assessment product.

## 3. Confirmed product decisions

The following decisions have been explicitly approved by the product owner:

| Area | Approved decision |
|---|---|
| Initial market | Iran |
| Instrument | Classical guitar only |
| MVP and pilot audience | Adults only |
| Platform | Android application + Web application |
| Interface language | Persian by default; multilingual foundation from day one |
| Directionality | RTL and LTR |
| Notation | Standard notation required; TAB optional when available for an item |
| Account ownership | Email verification |
| Mobile OTP | Not used for login in this MVP |
| Assigned practice reports | Shared with the assigning teacher by default, with clear notice to the student |
| Student recordings | Recording/upload/submission of student audio or video is outside MVP |
| Infrastructure | Core service must be accessible to users in Iran; avoid mandatory foreign runtime dependencies |

### 3.1 Adult-only MVP policy

The MVP and its initial pilot are restricted to adults. For product operations, the proposed minimum account age is 18 years; this threshold must be validated against applicable law and legal advice before public release.

Children and teenagers are not eligible for MVP accounts or pilot participation. Guardian accounts, consent workflows, child safeguarding, and minor-specific teacher controls are deferred to a future release. The long-term product vision may include younger learners, but that does not change the adult-only MVP gate.

The product must not collect unnecessary sensitive personal information. The age-gating mechanism and handling of inaccurate age declarations require a documented policy and legal review.

## 4. Users and roles

### 4.1 Student
- Creates and manages an independent account.
- Browses published classical-guitar learning content.
- Views assigned exercises.
- Uses supported practice tools.
- Records practice completion and optional self-assessment.
- Maintains private notes and personal history.
- Controls sharing of self-selected practice records.

### 4.2 Teacher
- Creates an account and maintains a teacher profile.
- Establishes an accepted educational relationship with a student.
- Assigns published content to a related student.
- Sets supported assignment details such as due date, target tempo, and repetitions.
- Views records shared by policy for assignments they created.
- Provides feedback.

Teacher qualification/identity verification is a proposed pilot control, not yet a fully specified approved workflow. The product owner must decide the required verification level before enabling open teacher discovery or invitations at scale.

### 4.3 Academy
Academy membership and context may be represented in the domain model where this does not create unnecessary MVP complexity. A full academy administration interface is deferred to Release 1b.

### 4.4 Sonara content staff
Content staff create, review, publish, version, retire, and block internal learning content, and maintain rights records.

## 5. Learning scope and content

- Classical guitar is the only supported instrument in the MVP.
- Initial learning content is created and managed by the Sonara team.
- Students cannot upload sheet-music PDFs or images for ingestion, OCR, or analysis.
- Published content versions are immutable.
- Every practice record and assignment must reference the exact content version to which it relates.
- Standard notation is required for an MVP content item. TAB may be supplied as an optional companion representation.
- Notation language/layout must remain usable inside Persian RTL screens; the notation itself must preserve its correct left-to-right musical presentation.

Each content item should support, as applicable:
- Title, description, instrument, level, category, learning objectives.
- Exercise or lesson instructions and practice steps.
- Standard notation source/rendering.
- Optional TAB representation.
- Sample audio owned or licensed for the intended use.
- Rights and provenance records for the composition/work, edition, arrangement, and recording as distinct assets where applicable.
- Publication state and immutable version identifier.

## 6. MVP capabilities — Release 1a

### 6.1 Identity and accounts
- Register and sign in using email or mobile number plus password.
- Verify email ownership before enabling account features that require a verified identity.
- Mobile OTP login is excluded.
- Provide password reset through the verified email channel.
- Do not reveal whether an email address belongs to an account in password-recovery responses.
- Revoke existing sessions after a successful password reset.
- Support a single account holding more than one role (for example, student and teacher), subject to permissions.
- Enforce the adult-only MVP eligibility policy.
- Support account deactivation, account deletion requests, and data export according to an approved retention policy; exact retention and erasure rules remain subject to legal review.

### 6.2 Content library
- Browse and search published classical-guitar content.
- Filter by available category, level, and learning objective.
- Open a content detail page with its title, description, level, objectives, notation, instructions, and permitted sample audio.
- Deny access to unpublished or blocked content.
- Display the exact content version being viewed.

### 6.3 Student practice
- View self-selected library items and teacher-assigned exercises.
- Follow exercise instructions and practice steps.
- Use a metronome with approved basic controls.
- Change tempo where the content supports tempo-controlled playback.
- Create a practice session linked to the exact content version.
- Record completion as done, partly done, or not done.
- Optionally record self-assessment and a comment.
- Keep a separate private note that is never exposed to teachers.
- View personal practice history.
- Cache selected content and queue practice records for later synchronization when offline.

### 6.4 Teacher–student relationship
- Establish a relationship through an invitation and student acceptance.
- Invitations must be unique, revocable, expirable, and unusable after acceptance or cancellation.
- A teacher may access a student's records only through an active relationship and the applicable record-level sharing policy.
- Each relationship is a separate access boundary; one student's relationship with one teacher does not grant access to another teacher.
- Ending a relationship revokes future access without deleting the student's history.
- Detailed teacher verification requirements remain an open product decision.

### 6.5 Assignments and feedback
- A teacher can assign a published content item to a student with whom they have an active relationship.
- An assignment references a fixed content version.
- Supported assignment fields may include instructions, due date, target tempo, and repetition count.
- The student sees the assignment and a clear explanation of what information will be shared with the assigning teacher.
- Practice reports associated with an assignment are visible to the assigning teacher by default.
- Self-assessment visibility follows the same disclosed assignment-sharing policy unless the student is given a separately approved control.
- Private notes are never shared.
- A teacher can add feedback to an assignment or shared practice record.
- Feedback does not alter completion or self-assessment.

### 6.6 Content administration
- Create and edit draft content.
- Submit content for review.
- Publish a new immutable content version.
- Retire content to prevent new assignments while preserving historical references.
- Block content when a rights, safety, or integrity issue requires assets to be unavailable.
- Record who performed publish, retire, or block actions and when.
- Maintain separate rights/provenance information for the work, edition/arrangement, and recording as applicable.

### 6.7 Basic history and reports

Student:
- Practice-session history.
- Completion status.
- Self-assessment and personal notes.
- Assigned exercise history and teacher feedback.

Teacher:
- Their own assignments.
- Assignment and reported-practice status.
- Last activity that is permitted to be shared.
- Shared self-assessment.
- Feedback they have submitted.

No performance score, correctness rating, or automatic playing assessment is implied.

## 7. Practice record model and terminology

| Record | Meaning |
|---|---|
| Assignment | A teacher's request to one student, tied to an exact content version |
| Practice session | One attempt at an item, with or without an assignment |
| Completion | Student declaration: done, partly done, or not done |
| Self-assessment | Optional student rating/comment about their own practice |
| Private note | Student-only note, separate from self-assessment |
| Teacher feedback | Teacher response to an assignment or shared session |
| Automatic assessment | Not built in the MVP |

An assignment may have the following user-facing states: Assigned, Started, Reported Done, Reviewed, Withdrawn. Overdue is derived from the due date and is not a completion or quality judgment.

A missing report means “no report has been submitted”; it must never be represented as proof that the student did not practise.

## 8. Privacy and authorization principles

- Authorization combines role, active relationship, record context, and explicit sharing policy.
- Default deny: access must be granted by an explicit rule.
- A teacher role alone grants no access to student data.
- Each teacher sees only their own assignments and records shared with them.
- Assigned-practice reports are shared with the assigning teacher by default, after clear notice to the student.
- Self-selected practice is private unless the student shares it.
- Private notes are never visible to teachers or other students.
- Ending a relationship stops future access; it does not erase the student's history.
- Revoking access cannot make a recipient forget information already viewed; the interface should not promise otherwise.
- Support access to personal data must be restricted and audited.
- The adult-only policy must be enforced consistently across registration, invitations, and relationship creation.

Account erasure, backup retention, legal holds, and anonymization rules require a documented policy before public launch.

## 9. Offline and Iran-accessible operation

The service is intended for users in Iran. The core user journey must not depend at runtime on a foreign third-party service that may be unreachable from Iran.

MVP requirements:
- The core service, authentication, content delivery, and synchronization must be reachable from the target market under tested network conditions.
- No mandatory foreign push, email, captcha, analytics, error-tracking, font, or CDN dependency may be assumed without a tested fallback.
- Email verification and recovery must use a provider and delivery path validated for the target market.
- Students can access previously cached content and create queued practice records offline.
- Synchronization must be retry-safe and must not create duplicate sessions.
- Push notifications are optional convenience, not the sole channel for assignment or feedback awareness.
- Backup and restore must be operationally tested.

Hosting jurisdiction, operating-company jurisdiction, sanctions, data protection, and content-rights implications remain legal and operational decisions; this document does not provide legal advice.

## 10. Localization and accessibility

- Persian is the default interface language.
- The application is multilingual from day one; English is the first additional interface language.
- Interface language and content language are independent.
- Support RTL and LTR layouts and mixed-direction text.
- Musical notation remains correctly oriented and legible within RTL interfaces.
- Persian and Latin digits must be handled consistently.
- Jalali date display and Gregorian/UTC storage should be supported; exact calendar behavior must be specified and tested.
- Responsive Web layouts must work on desktop and mobile browsers.
- Accessibility requirements must be converted into testable acceptance criteria before release.

## 11. Non-functional requirements — proposed targets

The following are starting proposals, not approved service-level commitments. Validate them against pilot devices, hosting, and team capacity.

| Area | Proposed target | Measurement |
|---|---|---|
| App cold start | ≤ 3 seconds at p95 on agreed mid-range Android device | Repeatable cold-start test |
| Cached score display | ≤ 3 seconds at p95 | Reference score set |
| API response | ≤ 500 ms at p95 for ordinary reads under agreed load | In-country probes and server logs |
| Availability | 99.5% monthly during pilot | Independent monitoring from Iran |
| Offline records | No lost or duplicated records in defined test suite | Network interruption/retry tests |
| Access control | Every approved access-matrix case covered by automated tests | CI security tests |
| Backup | Restore drill completed before public release | Documented restore exercise |
| Localization | No broken RTL/LTR or untranslated critical flow | Persian and English device review |
| Logging | No passwords, tokens, private notes, or unnecessary personal content | Automated scan and review |

Minimum Android and browser versions must be selected from actual pilot-device data.

## 12. Explicitly out of MVP

- Children and teenagers as MVP or pilot users.
- Guardian accounts, parental dashboard, and guardian-consent workflow.
- Student audio/video recording, upload, or submission to teachers.
- Automatic pitch detection or pitch accuracy.
- Detection of wrong or missed notes.
- Automatic rhythm/timing accuracy.
- Live microphone-based performance analysis.
- Mandatory integration with SonaraAudioEngine.
- Integration with SonaraVocalRemover.
- Student-uploaded sheet music, OCR, or PDF/image analysis.
- Note-to-string/fret extraction.
- Instruments other than classical guitar.
- Teacher-created/published learning content.
- Direct messaging or social networking.
- Payments, subscriptions, and billing.
- Full academy management UI (Release 1b).
- Advanced gamification, ranking, and competition.

## 13. Release plan

### Release 1a — Student and teacher learning loop
Identity and email verification; adult eligibility; content library; standard notation and optional TAB; sample audio; metronome; practice sessions; completion; self-assessment; history; teacher–student relationship; assignments; disclosed report sharing; teacher feedback; content administration; offline practice queue; privacy/security tests; backup/restore; Iran-accessibility validation.

### Release 1b — Academy management
Academy administration, membership, teacher/student organization, groups, and academy-context reporting.

### Future releases
Younger learners after a separate safeguarding and legal workstream; guardian functionality; student audio submission if validated; additional instruments; automatic audio analysis; optional integrations with independent Sonara audio projects.

## 14. Pilot proposal

The following is a proposal from the review, not an approved commitment:
- Closed pilot.
- 5–10 teachers.
- 30–60 adult students.
- 6–8 weeks.
- No minor participants.
- Free pilot; no billing implementation.
- Validate teacher adoption, student practice continuity, assignment reporting, feedback use, notation usability, and offline reliability.

Pilot size, recruitment, success thresholds, and teacher verification process require product-owner approval.

## 15. Open decisions and assumptions

1. Exact email verification and transactional-email provider, including deliverability from Iran.
2. Whether teacher identity/qualification verification is mandatory for every pilot teacher and what evidence is sufficient.
3. Exact invitation lifecycle, expiry duration, and resend/cancel rules.
4. Whether students may independently hide self-assessment on an assigned exercise after the default-sharing notice.
5. Exact metronome controls and tempo range.
6. Notation rendering implementation after a device spike with real classical-guitar scores.
7. Initial content volume, curriculum owner, reviewer, and rights evidence.
8. Hosting and operating-company jurisdiction, subject to legal review.
9. Account deletion, export, retention, backup rotation, and support-access policy.
10. Pilot participants, budget, timeline, and measurable success thresholds.
11. Whether academy context is represented in Release 1a data only or deferred entirely to 1b.

## 16. Architecture constraints (not stack decisions)

- SonaraLearning remains an independent repository and product.
- SonaraAudioEngine and SonaraVocalRemover remain independent projects.
- No audio-engine dependency is required for MVP.
- Identity is independent of teacher/student relationships.
- One account may hold multiple roles.
- Relationships are explicit, independently revocable access boundaries.
- Published content versions are immutable.
- Assignments and practice sessions reference exact content versions.
- Offline writes use client-generated stable identifiers and idempotent synchronization.
- Interface locale is independent of content locale.
- Core runtime operation must be validated for Iran-accessible deployment.

## 17. MVP release acceptance summary

Release 1a is ready for pilot only when:
1. An eligible adult can register, verify email, sign in, and recover access.
2. A teacher can establish an accepted relationship with an eligible adult student.
3. The teacher can assign a published exercise tied to a fixed content version.
4. The student can view notation (standard notation, plus TAB where available), instructions, and permitted sample audio.
5. The student can practise with the metronome and record a practice session.
6. The student can record completion and optional self-assessment without implying automatic correctness.
7. The student can work with cached content and queue a session offline; synchronization is idempotent.
8. The assigning teacher can see the disclosed assignment report and provide feedback.
9. Private notes and unrelated students' data remain inaccessible to the teacher.
10. Ending a relationship revokes future access without deleting the student's own history.
11. Content publishing, retirement, and blocking preserve immutable historical references.
12. Core flows, email delivery, content delivery, and synchronization are tested from the target Iranian network environment.
13. Security, backup/restore, privacy notice, support, and deletion policies pass the release gate.

## Appendix A — Terminology

| Term | Definition |
|---|---|
| Student | Learner using the platform |
| Teacher | Educator linked to a student through an explicit relationship |
| Assignment | Exercise assigned by a teacher |
| Practice session | One recorded attempt |
| Completion | Student's report of whether the practice was done |
| Self-assessment | Student's own assessment |
| Teacher feedback | Teacher's response |
| Content version | Immutable published version of a learning item |
| Automatic assessment | Machine-generated evaluation of playing; excluded from MVP |
