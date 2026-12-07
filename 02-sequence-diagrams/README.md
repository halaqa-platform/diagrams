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
