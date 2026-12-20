# Sequence diagrams

One diagram per feature. Each one shows the frontend (React page and its API helper) and the backend (endpoint, service, database, email, files).


## Authentication

- [Student sign-up](images/01-student-sign-up.png) — [source](src/01-student-sign-up.puml)
- [Verify email and resend verification](images/02-verify-email.png) — [source](src/02-verify-email.puml)
- [Login (student / teacher / academy / system admin portals)](images/03-login.png) — [source](src/03-login.puml)
- [Continue with Google](images/04-google-login.png) — [source](src/04-google-login.puml)
- [Session refresh (expired access token)](images/05-refresh-session.png) — [source](src/05-refresh-session.puml)
- [Logout (this device / all devices)](images/06-logout.png) — [source](src/06-logout.puml)
- [Forgot password and reset password](images/07-forgot-reset-password.png) — [source](src/07-forgot-reset-password.puml)

## Academy registration and review

- [Register an academy (2 steps: academy details, then owner details)](images/08-register-academy.png) — [source](src/08-register-academy.puml)
- [Rejected academy applies again](images/09-academy-reapply.png) — [source](src/09-academy-reapply.puml)
- [System Admin reviews an academy request](images/10-review-academy-request.png) — [source](src/10-review-academy-request.puml)

## Teacher sign-up and review

- [Independent teacher applies (ID photos + certificates)](images/11-independent-teacher-apply.png) — [source](src/11-independent-teacher-apply.puml)
- [Teacher checks their application status (status pass)](images/12-teacher-application-status.png) — [source](src/12-teacher-application-status.puml)
- [System Admin reviews a teacher application](images/13-review-teacher-application.png) — [source](src/13-review-teacher-application.puml)

## Academy invitations

- [Academy invites a teacher or an admin by email](images/14-send-invitation.png) — [source](src/14-send-invitation.puml)
- [List, resend and cancel pending invitations](images/15-manage-invitations.png) — [source](src/15-manage-invitations.puml)
- [Teacher signs up with an academy invitation code](images/16-teacher-joins-with-code.png) — [source](src/16-teacher-joins-with-code.puml)
- [Admin signs up with an academy invitation code](images/17-admin-joins-with-code.png) — [source](src/17-admin-joins-with-code.puml)
- [Existing teacher accepts or declines an invitation from the email link](images/18-accept-invitation-link.png) — [source](src/18-accept-invitation-link.puml)

## Academy management

- [Academy members list (owner, admins, teachers)](images/19-academy-members-list.png) — [source](src/19-academy-members-list.puml)
- [Transfer academy ownership (API only, no screen yet)](images/21-transfer-ownership.png) — [source](src/21-transfer-ownership.puml)
- [Academy profile: own view, edit, public page](images/22-academy-profile.png) — [source](src/22-academy-profile.puml)

## Profiles

- [Student views and edits their profile](images/23-student-profile.png) — [source](src/23-student-profile.puml)
- [Teacher profile: edit own, public view](images/24-teacher-profile.png) — [source](src/24-teacher-profile.puml)

## Access control

- [Role-protected pages and API policies](images/25-route-guard-role-check.png) — [source](src/25-route-guard-role-check.puml)

## Academy access and membership

- [Cross-academy request is blocked (admin of academy A asks for academy B)](images/26-cross-academy-request-blocked.png) — [source](src/26-cross-academy-request-blocked.puml)
- [Teacher leaves an academy: their halaqat are reassigned or paused](images/27-teacher-leaves-academy.png) — [source](src/27-teacher-leaves-academy.puml)

## Halaqat and catalogue

- [Teacher uploads (or replaces) a halaqa material](images/28-halaqa-material-upload.png) — [source](src/28-halaqa-material-upload.puml)
- [Teacher proposes a halaqa → academy admin approves or rejects](images/29-halaqa-request-review.png) — [source](src/29-halaqa-request-review.puml)
- [Catalogue search with filters](images/30-catalogue-search.png) — [source](src/30-catalogue-search.puml)

## Enrollment and payments (proposed)

- [Student enrolls in an open halaqa (live or replay)](images/31-enroll-open-halaqa.png) — [source](src/31-enroll-open-halaqa.puml)
- [Student chooses a pricing model → redirect to the payment gateway](images/32-checkout-pricing-model.png) — [source](src/32-checkout-pricing-model.puml)
- [Payment gateway webhook (idempotent)](images/33-payment-webhook.png) — [source](src/33-payment-webhook.puml)
- [Student requests to join → teacher accepts or declines](images/34-join-request-decision.png) — [source](src/34-join-request-decision.puml)
- [Monthly payment reminder before the due date](images/35-monthly-payment-reminder.png) — [source](src/35-monthly-payment-reminder.puml)
- [Subscription becomes past_due → academy admin notified](images/36-subscription-past-due.png) — [source](src/36-subscription-past-due.puml)
- [Academy admin exports transactions as CSV](images/37-transactions-csv-export.png) — [source](src/37-transactions-csv-export.puml)
- [Per-session payment before a session; unpaid at start → admin notified](images/38-per-session-payment.png) — [source](src/38-per-session-payment.puml)
- [Student switches pricing model (per session ↔ monthly)](images/39-switch-pricing-model.png) — [source](src/39-switch-pricing-model.puml)
- [Replay enrollment → one-time payment](images/40-replay-enrollment.png) — [source](src/40-replay-enrollment.puml)
- [Student withdraws, or teacher / admin removes a student from a halaqa](images/41-withdraw-student.png) — [source](src/41-withdraw-student.puml)

## Notifications (proposed)

- [Notification dispatch: event → preferences → channels](images/42-notification-dispatch.png) — [source](src/42-notification-dispatch.puml)
- [Delivery failure → retry, then fallback channel](images/43-notification-delivery-retry.png) — [source](src/43-notification-delivery-retry.puml)
- [Web push opt-in](images/44-web-push-opt-in.png) — [source](src/44-web-push-opt-in.puml)
- [Notification bell: unread count + mark as read](images/45-notification-bell.png) — [source](src/45-notification-bell.puml)

## Live sessions, coursework, feed and dashboards (proposed)

- [Schedule, reschedule or cancel a session](images/46-schedule-session.png) — [source](src/46-schedule-session.puml)
- [Send upcoming session reminders](images/47-session-reminders.png) — [source](src/47-session-reminders.puml)
- [Join a live session](images/48-join-live-session.png) — [source](src/48-join-live-session.puml)
- [Fetch and publish a session recording](images/49-publish-session-recording.png) — [source](src/49-publish-session-recording.puml)
- [Capture and correct attendance](images/50-capture-correct-attendance.png) — [source](src/50-capture-correct-attendance.puml)
- [Watch an authorized recording](images/51-watch-session-recording.png) — [source](src/51-watch-session-recording.puml)
- [Record session topic and Quran progress](images/52-record-quran-progress.png) — [source](src/52-record-quran-progress.puml)
- [Create an assignment and notify students](images/53-create-session-assignment.png) — [source](src/53-create-session-assignment.puml)
- [Submit or resubmit an assignment](images/54-submit-assignment.png) — [source](src/54-submit-assignment.puml)
- [Teacher grades the latest submission](images/55-grade-assignment.png) — [source](src/55-grade-assignment.puml)
- [Take a quiz and calculate automatic scores](images/56-take-quiz.png) — [source](src/56-take-quiz.puml)
- [Teacher grades short answers](images/57-grade-short-answers.png) — [source](src/57-grade-short-answers.puml)
- [View grades after release](images/58-view-released-grades.png) — [source](src/58-view-released-grades.puml)
- [Generate monthly report and export PDF](images/59-monthly-report-pdf.png) — [source](src/59-monthly-report-pdf.puml)
- [Write teacher feedback or rate an academy](images/60-teacher-feedback-academy-rating.png) — [source](src/60-teacher-feedback-academy-rating.puml)
- [Release grades and quiz results](images/61-release-grades.png) — [source](src/61-release-grades.puml)
- [Calculate weighted final grade](images/62-weighted-final-grade.png) — [source](src/62-weighted-final-grade.puml)
- [Request and issue a student certificate](images/63-issue-student-certificate.png) — [source](src/63-issue-student-certificate.puml)
- [Verify a certificate using its code](images/64-verify-certificate.png) — [source](src/64-verify-certificate.puml)
- [Automatically check badge eligibility](images/65-award-badges.png) — [source](src/65-award-badges.puml)
- [Revoke a student certificate](images/66-revoke-certificate.png) — [source](src/66-revoke-certificate.puml)
- [Publish a teacher or academy post to the feed](images/67-publish-feed-post.png) — [source](src/67-publish-feed-post.puml)
- [Share an eligible certificate in the feed](images/68-share-certificate-post.png) — [source](src/68-share-certificate-post.puml)
- [Submit and review a student post](images/69-review-student-post.png) — [source](src/69-review-student-post.puml)
- [React or comment on a post](images/70-react-comment.png) — [source](src/70-react-comment.puml)
- [View profile sections by visibility](images/71-profile-section-visibility.png) — [source](src/71-profile-section-visibility.puml)
- [Load the role dashboard summary](images/72-role-dashboard-summary.png) — [source](src/72-role-dashboard-summary.puml)

Profile view/edit diagrams are already covered by 22–24 above. Proposed workflows and unconfirmed provider behavior are labeled in the diagrams.


## Tajweed AI

- [Practice recitation and AI feedback](images/73-practice-recitation-and-ai-feedback.svg) — [source](src/73-practice-recitation-and-ai-feedback.puml)
- [Audio validation and one-ayah limits](images/74-audio-validation-and-one-ayah-limits.svg) — [source](src/74-audio-validation-and-one-ayah-limits.puml)
- [Low confidence and service failure](images/75-low-confidence-and-service-failure.svg) — [source](src/75-low-confidence-and-service-failure.puml)
- [Practice history and private progress](images/76-practice-history-and-private-progress.svg) — [source](src/76-practice-history-and-private-progress.puml)
- [Access control for private Tajweed results](images/77-access-control-for-private-tajweed-results.svg) — [source](src/77-access-control-for-private-tajweed-results.puml)
- [Explore a highlighted Quran word](images/78-explore-a-color-coded-tajweed-rule.svg) — [source](src/78-explore-a-color-coded-tajweed-rule.puml)
- [From-memory assessment](images/79-from-memory-assessment.svg) — [source](src/79-from-memory-assessment.puml)

## AI Chatbot

- [Grounded Quran and Tafseer answers](images/80-grounded-quran-and-tafseer-answers.svg) — [source](src/80-grounded-quran-and-tafseer-answers.puml)
- [Religious scope and refusal rules](images/81-religious-scope-and-refusal-rules.svg) — [source](src/81-religious-scope-and-refusal-rules.puml)
- [Chat rate limiting policy](images/82-chat-request-rate-limit.svg) — [source](src/82-chat-request-rate-limit.puml)
- [Reopen a conversation](images/83-reopen-a-conversation.svg) — [source](src/83-reopen-a-conversation.puml)
- [Open a cited source](images/84-open-a-cited-source.svg) — [source](src/84-open-a-cited-source.puml)
- [Ask about a Quran verse](images/85-ask-about-a-quran-verse.svg) — [source](src/85-ask-about-a-quran-verse.puml)
- [Course material questions excluded from chat](images/86-course-materials-out-of-scope.svg) — [source](src/86-course-materials-out-of-scope.puml)
- [Course summaries and practice quizzes excluded from chat](images/87-course-generation-out-of-scope.svg) — [source](src/87-course-generation-out-of-scope.puml)
- [Delete a conversation and its citations](images/88-delete-a-conversation-and-its-citations.svg) — [source](src/88-delete-a-conversation-and-its-citations.puml)

## Recommendations

- [Student preferences and onboarding](images/89-student-preferences-and-onboarding.svg) — [source](src/89-student-preferences-and-onboarding.puml)
- [Personalized course recommendations](images/90-personalized-course-recommendations.svg) — [source](src/90-personalized-course-recommendations.puml)
- [Refresh recommendations after progress](images/91-refresh-recommendations-after-progress.svg) — [source](src/91-refresh-recommendations-after-progress.puml)
- [Exclude an unwanted recommendation](images/92-exclude-an-unwanted-recommendation.svg) — [source](src/92-exclude-an-unwanted-recommendation.puml)

## Live Quizzes

- [Launch a live quiz](images/93-launch-a-live-quiz.svg) — [source](src/93-launch-a-live-quiz.puml)
- [Timed answers and live standings](images/94-timed-answers-and-live-standings.svg) — [source](src/94-timed-answers-and-live-standings.puml)
- [Cumulative course leaderboard](images/95-cumulative-course-leaderboard.svg) — [source](src/95-cumulative-course-leaderboard.puml)

## Social

- [Find a peer and request friendship](images/96-find-a-peer-and-request-friendship.svg) — [source](src/96-find-a-peer-and-request-friendship.puml)
- [Publish student availability](images/97-publish-student-availability.svg) — [source](src/97-publish-student-availability.puml)
- [Private messaging between friends](images/98-private-messaging-between-friends.svg) — [source](src/98-private-messaging-between-friends.puml)
- [Block a user and remove friendship](images/99-block-a-user.svg) — [source](src/99-block-a-user.puml)
- [Route a user or message report](images/100-route-a-user-or-message-report.svg) — [source](src/100-route-a-user-or-message-report.puml)
- [Request a study partnership](images/101-request-a-study-partnership.svg) — [source](src/101-request-a-study-partnership.puml)
- [Join an in-platform partner session](images/102-run-a-study-partner-session.svg) — [source](src/102-run-a-study-partner-session.puml)
- [Teacher oversight of study sessions](images/103-teacher-oversight-of-partner-meetings.svg) — [source](src/103-teacher-oversight-of-partner-meetings.puml)
- [Course WhatsApp invitation link](images/104-course-whatsapp-link.svg) — [source](src/104-course-whatsapp-link.puml)
- [Messaging between students and course teachers](images/105-teacher-and-student-messaging.svg) — [source](src/105-teacher-and-student-messaging.puml)
- [Delete a direct message](images/106-delete-a-direct-message.svg) — [source](src/106-delete-a-direct-message.puml)

## Flashcards

- [Create and approve course flashcards](images/107-create-and-review-a-flashcard.svg) — [source](src/107-create-and-review-a-flashcard.puml)
- [Assign a deck and view learner progress](images/108-assign-a-flashcard-deck.svg) — [source](src/108-assign-a-flashcard-deck.puml)
- [Review cards using spaced repetition](images/109-spaced-repetition-review.svg) — [source](src/109-spaced-repetition-review.puml)
