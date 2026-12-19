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
- [Grant admin by email / deactivate a member (API only, no screen yet)](images/20-grant-admin-and-deactivate.png) — [source](src/20-grant-admin-and-deactivate.puml)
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
