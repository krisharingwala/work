# ZF-2 [fe]: login detail
Status: Draft

## 1. Problem and outcome

CodeIgniter users need a clear, professional login screen that can be used to sign in to the admin area. The page must use React and MUI, validate the email and password before submission, and preserve the existing `User::loginChk()` authentication and session flow.

The change is successful when submit-time field validation is visible and credential submission either redirects a valid admin to `/admin` or keeps an invalid attempt on the login page with field errors.

## 2. Scope

### In scope

- Replace `application/views/login.php` with a React/MUI login form.
- Add React and MUI frontend build/configuration.
- Validate required email and password values and email format on submit.
- Call the existing `User::loginChk()` endpoint for credentials and retain its `log_user` session behavior.
- Show field-level errors below inputs with red borders.
- Redirect successful authentication to the existing admin page.
- Add focused frontend and authentication tests.

### Out of scope

- Password reset behavior beyond the existing forgot-password link.
- Remember-me behavior, account registration, social login, or a new authentication API.
- Design changes to the admin application outside login.
- Changing the credential encryption or database lookup implementation.

## 3. Requirements

- R1: The login page must render an email field, password field, forgot-password link, remember-me control, and Login submit button using React and MUI components.
- R2: Clicking Login must validate the email and password before calling the authentication endpoint.
- R3: Missing email, malformed email, or missing password must produce a field-level error beneath the relevant field and a red border on that field.
- R4: Valid credentials must set the existing `log_user` session value and redirect the browser to the admin page.
- R5: Invalid credentials must leave the browser on the login page and display field-level authentication errors with red borders.
- R6: The login page must use the existing PHP/CodeIgniter login view route and the existing `User::loginChk()` AJAX endpoint.
- R7: The implementation must include TypeScript strict-mode frontend code with no `any` in public interfaces.
- R8: The implementation must include tests for validation, success, invalid credentials, and endpoint failure behavior.

## 4. Acceptance criteria

- AC1 (R1): Given a user opens `/`, When the login view loads, Then the page displays MUI email and password fields, a forgot-password link, a remember-me checkbox, and a Login button. Check: e2e test.
- AC2 (R1): Given the login page is loaded at desktop and mobile viewport widths, When the page is rendered, Then the form remains visible without horizontal page overflow. Check: screenshot plus manual responsive check.
- AC3 (R2): Given email is `person@example.com` and password is `secret`, When the Login button is clicked, Then a POST request is sent once to `user/loginChk` with those values. Check: unit test.
- AC4 (R2): Given email is blank and password is blank, When Login is clicked, Then no authentication request is sent and both field validation messages are shown. Check: unit test.
- AC5 (R3): Given email is blank, When Login is clicked, Then an error is shown below the email field and its border is red. Check: e2e test.
- AC6 (R3): Given email is `not-an-email`, When Login is clicked, Then an email-format error is shown below the email field and its border is red. Check: unit test.
- AC7 (R3): Given password is blank, When Login is clicked, Then an error is shown below the password field and its border is red. Check: e2e test.
- AC8 (R4): Given `person@example.com` and `secret` match an admin in `users`, When Login is clicked, Then `User::loginChk()` sets `log_user` to `person@example.com` and the browser is redirected to `/admin`. Check: integration test.
- AC9 (R5): Given email and password do not match an admin, When Login is clicked, Then the login page remains displayed and authentication error text is shown below the email and/or password fields with red borders. Check: e2e test.
- AC10 (R6): Given the application is running, When `/` is requested, Then `User::index()` serves `application/views/login.php`. Check: integration test.
- AC11 (R6): Given valid-looking credentials are submitted, When the React form posts to `user/loginChk`, Then the existing controller receives `email` and `password` and returns its existing `success` or `error` text. Check: integration test.
- AC12 (R7): Given the frontend implementation is built, When TypeScript strict compilation runs, Then compilation succeeds and no public interface contains `any`. Check: build and static type check.
- AC13 (R8): Given `user/loginChk` is unreachable or returns a non-success response other than `error`, When Login is clicked, Then the form remains usable and displays a visible authentication/service error without clearing entered values. Check: unit/e2e test.
- AC14 (R8): Given the frontend test suite and PHP test suite are available, When the repository test command runs, Then all login validation, endpoint, success, and failure tests pass. Check: `pnpm test`.

## 5. Technical design

### Components and files

- `application/views/login.php`: serve the React application mount point and frontend bundle; retain the `/` route through `User::index()`.
- Frontend source and build files: introduce a React/MUI package manifest and TypeScript build configuration, with login components and submit logic in a dedicated frontend directory or `assets/js/`.
- `assets/js/script.js`: remove or stop invoking the legacy jQuery submit handler once React owns the Login button.
- `application/controllers/user.php`: preserve `User::loginChk()` behavior and `log_user`; only change it if request/response handling or CSRF support is needed by the build.
- `application/models/login_model.php`: preserve credential lookup; no schema or password-rule change is planned.
- `application/controllers/admin.php`: preserve `/admin` redirect target and session-dependent behavior.

### Behavior

- The form submits only after trimming email/password and running client-side required and email-format checks.
- On invalid credentials (`error`), the UI remains on `/` and adds field-level authentication errors and red borders.
- On `success`, the UI displays no login form state change and redirects to `admin`; the controller continues to set `log_user`.
- Network, HTTP, or unexpected endpoint failures must show a visible service error and preserve entered values.
- No credentials or password data should be stored in frontend state outside the submit lifecycle or browser storage.

### Data and interfaces

- POST fields remain `{ email: string, password: string }`.
- Endpoint responses remain the existing text values `success` or `error`.
- No database migration or schema change is planned.

### Failure handling

- Client validation failures do not call the endpoint.
- Server authentication failures stay on `/` and do not create a session.
- Transport or unexpected responses do not redirect or claim success.

## 6. Risks and open points

- The Jira body provides no exact visual mock. “Professional-looking” is therefore checked against a coherent MUI layout, spacing, responsive behavior, and no overflow, not pixel parity.
- The exact authentication-error copy is not specified. The implementation may retain the existing text `Wrong Username Or Password !!`, or use a concise MUI field error such as `Invalid email or password`; this must be approved before implementation if copy is treated as a contract.
- The existing password handling transforms input with `strrev(md5(...))` plus base64. This spec preserves it; a migration to stronger password storage is out of scope.
- The repository has no existing frontend build or test framework. Build and test setup are required implementation decisions, not evidence of a pre-existing pattern.
- No graph tool is available in this session, so the technical design is based on direct repository reads of the login view, controller, model, routes, and script.

## 7. Traceability

| Requirement | Acceptance criteria | Planned check |
|---|---|---|
| R1 | AC1, AC2 | React/MUI e2e test and responsive screenshot/manual check |
| R2 | AC3, AC4 | Frontend unit test |
| R3 | AC5, AC6, AC7 | Frontend unit/e2e tests |
| R4 | AC8 | PHP/CodeIgniter integration test |
| R5 | AC9 | Frontend e2e test |
| R6 | AC10, AC11 | PHP integration test |
| R7 | AC12 | Strict TypeScript build/type check |
| R8 | AC13, AC14 | Frontend unit/e2e and repository test suite |

## 8. Tasks

- `frontend-login`: React/MUI login form, validation, submit UI, and frontend test setup (paths: `package.json`, `package-lock.json`, `tsconfig.json`, `vite.config.ts`, `application/views/login.php`, `assets/js/`, `assets/css/`)
- `auth-integration`: preserve and verify the existing login endpoint/session/admin flow (paths: `application/controllers/user.php`, `application/controllers/admin.php`, `application/models/login_model.php`, `application/config/routes.php`, `tests/`)
