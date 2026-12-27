# SonaraLearning — Functional Requirements and Acceptance Criteria

- Version: 0.1
- Applies to: Release 1a MVP
- Status: Proposed specification derived from approved Product Definition v0.2
- Audience: Product, design, engineering, QA, and external reviewers

> These requirements operationalize the product baseline. Where a workflow detail is not yet approved, it is labelled as a proposal or an open decision rather than silently treated as a product decision.

## 1. Scope and actors

Actors:
- Adult student (MVP eligibility policy: 18+; legal validation required).
- Teacher.
- Sonara content staff (author/reviewer/publisher permissions may be combined initially, subject to audit).
- Restricted support/admin staff.

Out of scope: minors, guardian workflows, student audio/video submission, automatic performance assessment, direct messaging, payments, full academy UI, and instruments other than classical guitar.

## 2. Identity and account requirements

### FR-ID-01 — Registration
A visitor can register using an email address or mobile number and a password. Email ownership must be verified. Mobile OTP login is not part of MVP.

Acceptance criteria:
- Given a new eligible adult visitor, when valid registration details are submitted, then one account is created in an unverified state.
- Given an unverified account, when the owner completes the email verification challenge, then the email is marked verified.
- Given a repeated registration request for an existing identity, then the system does not create a duplicate account.
- Given a registration request with an ineligible age declaration under the MVP policy, then account activation is refused and no teacher–student relationship can be created.
- Verification challenge expiry, resend limits, and abuse controls must be specified before implementation.

### FR-ID-02 — Sign-in
Acceptance criteria:
- A user with valid credentials can sign in.
- An unverified email account cannot use features that require verified ownership.
- Repeated failed sign-in attempts are rate-limited.
- The UI does not disclose unnecessary account existence information.

### FR-ID-03 — Password recovery
Acceptance criteria:
- A user can request a reset through the verified email channel.
- The response is indistinguishable whether or not the supplied email exists.
- A successful reset revokes existing sessions.
- Reset tokens are single-use, expire, and are stored safely.
- Recovery email deliverability must be tested from the target Iranian network environment.

### FR-ID-04 — Roles
Acceptance criteria:
- One account may hold both student and teacher roles.
- Role membership alone does not grant access to another user's data.
- Authorization is evaluated for each request using role, active relationship, record context, and sharing policy.

### FR-ID-05 — Account lifecycle
Acceptance criteria:
- A user can sign out of the current session.
- A user can request account deletion and data export through a defined support/product flow.
- The system records the request and applies the approved retention/erasure policy.
- Exact retention periods and backup deletion behavior remain open pending legal review.

## 3. Content library and versioning

### FR-CONT-01 — Browse published content
Acceptance criteria:
- A student can browse published classical-guitar items.
- Search/filter results include only items the student is allowed to access.
- Unpublished or blocked content is not disclosed through direct URL/ID access.

### FR-CONT-02 — Content detail
Acceptance criteria:
- A published item detail page shows title, description, level, learning objectives, instructions, and permitted assets.
- Standard notation is available for an MVP item.
- TAB is shown only when an approved TAB representation exists.
- Sample audio is shown only when its rights status permits use.
- The displayed content version is identifiable.

### FR-CONT-03 — Immutable versions
Acceptance criteria:
- Editing a published item creates a new draft/version; it does not mutate the published version.
- An assignment and practice session continue to reference the exact version originally assigned/viewed.
- A retired item cannot be newly assigned, but historical references remain readable subject to rights/safety state.
- A blocked item makes affected assets unavailable while retaining a minimal historical identity and audit trail.

### FR-CONT-04 — Content workflow
Acceptance criteria:
- Content staff can create and edit drafts.
- Publication is blocked when required fields or required rights evidence are missing.
- Publish, retire, and block actions record actor and timestamp.
- The initial permission model for author, reviewer, and publisher must be documented before content production scales.

## 4. Student practice

### FR-PR-01 — Start a practice session
Acceptance criteria:
- A student can start a session from a published library item or an active assignment.
- The session references the exact content version.
- A session may optionally reference one assignment.
- The system supports multiple sessions for one assignment.
- A session is not automatically created merely because a student opens a content page.

### FR-PR-02 — Record completion
Acceptance criteria:
- The student can record one of: Done, Partly done, Not done.
- Completion is a student declaration, not a correctness result.
- The student can save a session without a self-assessment.
- A missing session/report is never presented as proof that no practice occurred.

### FR-PR-03 — Self-assessment
Acceptance criteria:
- Self-assessment is optional.
- The assessment scale and labels are consistent across the application.
- A student comment is stored separately from the private note.
- The UI labels it as the student's own assessment, not a teacher-verified result.

### FR-PR-04 — Private note
Acceptance criteria:
- A student can add/edit a private note associated with their own practice.
- The note is not returned by teacher-facing APIs or teacher screens.
- Support access, if ever required, is restricted and audited.
- Private notes are not copied into teacher feedback or assignment summaries.

### FR-PR-05 — Practice history
Acceptance criteria:
- Students can view their own sessions, completion, self-assessment, private notes, and related teacher feedback.
- Historical sessions continue to reference their original content version.
- Students can distinguish assigned practice from self-selected practice.

## 5. Teacher–student relationships

### FR-REL-01 — Invitation
Acceptance criteria:
- A teacher can invite an eligible adult student using an approved invitation channel.
- An invitation is unique, expires, and can be cancelled.
- An accepted, expired, or cancelled invitation cannot create another relationship.
- Invitation acceptance displays the teacher identity and a clear summary of the data-sharing policy.
- Invitation channel, expiry duration, and teacher verification level remain open decisions.

### FR-REL-02 — Accept relationship
Acceptance criteria:
- The student must explicitly accept the invitation.
- A relationship becomes active only after successful acceptance.
- The event is audited with actor and timestamp.
- A relationship cannot be activated for an ineligible account.

### FR-REL-03 — Multiple relationships
Acceptance criteria:
- A student may have multiple teachers.
- Each relationship is an independent access boundary.
- A teacher sees only their own assignments and records shared with them.
- A teacher cannot infer another teacher's existence or private activity from denied responses.

### FR-REL-04 — End relationship
Acceptance criteria:
- An authorized party can end a relationship according to the approved policy.
- Future teacher access is denied from the next authorization check.
- The student's own practice history remains available to the student.
- The former teacher does not retain access through cached application data after the next successful sync.
- Pending offline sessions remain owned by the student and are not disclosed to a former teacher.

## 6. Assignments and teacher feedback

### FR-ASG-01 — Create assignment
Acceptance criteria:
- A teacher can assign a published item only to a student with an active relationship.
- The assignment references a fixed content version.
- The teacher can set supported fields such as due date, instruction, target tempo, and repetition count.
- The student is shown the assignment and the sharing notice before or when the assignment becomes actionable.
- A teacher without an active relationship receives no student data.

### FR-ASG-02 — Assignment status
Acceptance criteria:
- The system distinguishes Assigned, Started, Reported Done, Reviewed, and Withdrawn.
- Overdue is derived from the due date.
- No state is named Passed, Correct, or Verified.
- If no report exists, the UI says no report has been submitted.

### FR-ASG-03 — Default sharing for assigned practice
Acceptance criteria:
- Reports for assigned practice are visible to the assigning teacher by default.
- The student receives clear notice of this rule.
- A teacher sees only reports for their own assignments.
- A second teacher cannot access the first teacher's assignment report unless separately shared.
- The final policy for hiding self-assessment separately from completion remains an open decision.

### FR-ASG-04 — Feedback
Acceptance criteria:
- A teacher can add feedback to an assignment or a shared practice session.
- The student can view feedback in their own history.
- Feedback creation does not modify completion or self-assessment.
- Feedback edits, if permitted, retain an audit history.
- Direct messaging is not introduced through feedback.

### FR-ASG-05 — Withdraw assignment
Acceptance criteria:
- A teacher can withdraw an assignment they created, subject to the approved policy.
- Withdrawal prevents new practice from being attributed as a new completion of that assignment.
- Existing student history remains intact.
- The effect on pending offline sessions is deterministic and documented.

## 7. Offline operation and synchronization

### FR-OFF-01 — Cache content
Acceptance criteria:
- A student can explicitly cache supported content and permitted assets.
- The UI identifies whether content is available offline.
- Cache invalidation does not rewrite historical content-version references.

### FR-OFF-02 — Queue practice records
Acceptance criteria:
- A student can save a practice session without a network connection when its content is cached.
- The session receives a stable client-generated identifier.
- The session is marked pending synchronization.
- The UI does not claim server synchronization until the server confirms it.

### FR-OFF-03 — Idempotent synchronization
Acceptance criteria:
- Retrying the same queued session does not create duplicates.
- A successful sync changes the local state to synchronized.
- A failed sync preserves the local record and provides a retry path.
- If the relationship ends while a session is pending, the record remains with the student and is not exposed to the former teacher.
- Conflict behavior for edits from multiple devices must be specified before implementation.

## 8. Privacy and authorization

### FR-SEC-01 — Default deny
Acceptance criteria:
- Every protected request is denied unless an explicit authorization rule permits it.
- Role-only checks are insufficient for student data.
- Authorization is enforced server-side, not only in the UI.

### FR-SEC-02 — Teacher data boundary
Acceptance criteria:
- Teacher access requires an active relationship and record-level permission.
- Cross-student and cross-teacher access tests are included in CI.
- Denied responses do not leak private record contents or unnecessary existence details.

### FR-SEC-03 — Sharing and revocation
Acceptance criteria:
- Assigned-practice sharing is disclosed to the student.
- Self-selected practice remains private unless shared.
- Private notes are never teacher-visible.
- Ending a relationship revokes future access.
- The interface does not promise deletion of information already seen by a teacher.

### FR-SEC-04 — Audit
Acceptance criteria:
- Relationship creation/end, invitation actions, content publication/blocking, and privileged support access are audited.
- Audit records include actor, action, target, and timestamp.
- Logs exclude passwords, tokens, private notes, and unnecessary personal content.

## 9. Localization and client behavior

### FR-LOC-01 — Persian and English
Acceptance criteria:
- Persian is the default interface language.
- English can be selected without changing the language of learning content.
- UI language and content language are independent.

### FR-LOC-02 — RTL/LTR and notation
Acceptance criteria:
- Persian screens use RTL layout.
- English screens use LTR layout.
- Mixed-direction strings render correctly.
- Music notation remains legible and musically oriented inside RTL screens.
- Persian and Latin digits are handled consistently.

### FR-LOC-03 — Responsive Web
Acceptance criteria:
- Core student and teacher flows work on supported mobile and desktop browsers.
- No core action requires a desktop-only hover interaction.

## 10. Iran-accessible operations

### FR-IR-01 — Runtime reachability
Acceptance criteria:
- Registration, sign-in, content delivery, assignment, practice sync, and feedback are tested from representative networks in Iran.
- A foreign third-party service is not a single point of failure for core flows without an approved fallback.
- Email verification and recovery delivery are tested from the target market.

### FR-IR-02 — Notifications
Acceptance criteria:
- Push is not the only way to learn about assignments or feedback.
- In-app state remains authoritative.
- Any email notification dependency is validated for deliverability and has a retry/visibility strategy.

### FR-IR-03 — Backup and restore
Acceptance criteria:
- Backups are encrypted and access-controlled.
- A restore drill is completed before pilot launch.
- Recovery objectives (RPO/RTO) are approved and tested; initial numerical targets remain proposed in the Product Definition.

## 11. Release gates

Release 1a cannot enter the adult pilot until:
- Identity, email verification, and password recovery pass end-to-end tests.
- Adult eligibility policy is implemented and legal review is completed.
- Teacher relationship and assignment access boundaries pass automated authorization tests.
- Content versioning and rights gates pass.
- Standard notation has been tested with representative classical-guitar scores on actual target devices.
- Offline queue and idempotent sync pass network interruption tests.
- Core flows have been validated from Iranian network environments.
- Privacy notice, support process, account deletion/export policy, backup/restore, and incident handling are documented.
- No student audio/video upload or automatic performance assessment is included unintentionally.

## 12. Open specification decisions

1. Teacher verification method and evidence.
2. Invitation delivery channel and expiry duration.
3. Exact self-assessment scale and whether it can be withheld separately on assigned work.
4. Metronome controls, supported time signatures, accents, and tempo range.
5. Multi-device offline conflict resolution.
6. Exact content rights evidence and staff approval roles.
7. Email provider and fallback.
8. Account retention, deletion, export, and backup rotation.
9. Android/browser support matrix.
10. Pilot recruitment and success thresholds.
