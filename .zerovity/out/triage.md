# Triage: SCRUM-4 / ZF-2

## Summary

Create a professional login page using React and MUI, with email and password validation on submit. Email requires a value and valid format; password requires a value. Field errors appear below each field with red borders. Valid credentials use the existing session flow and redirect to the admin page; invalid credentials remain on the login page with field errors.

## Evidence

- Jira source: `https://krisharingwala.atlassian.net/browse/SCRUM-4` (ticket text and answers are in `.zerovity/context/CONTEXT.md`).
- The login UI is `application/views/login.php`; submit handling is `assets/js/script.js`.
- The AJAX endpoint is `User::loginChk()` in `application/controllers/user.php`.
- Credential validation is in `application/models/login_model.php`.
- Successful login sets `log_user` in `application/controllers/user.php` and redirects to `admin`; admin session data is handled in `application/controllers/admin.php`.
- No MUI/React package or login test suite was found. The repository is PHP/CodeIgniter with jQuery/Bootstrap assets.
- No package manifest or frontend build configuration was found.

## Complexity and risk

- **Complexity: M** — The change adds React/MUI and a frontend build to a PHP/CodeIgniter app, replaces the login view, and adds submit validation while preserving the existing endpoint and session flow.
- **Risk: high** — The work touches authentication, credentials, session state, and account access.

## Gaps

- The Jira body contains work-management onboarding copy, not login acceptance criteria.
- No screenshot or exact visual reference is provided; "professional-looking" remains subjective.
- No explicit copy for invalid credential or network/server errors is provided.
- No existing test framework or React build setup is available, so tooling and test setup remain implementation decisions.

## Recommendation

The remaining questions are resolved. Proceed with a focused SPEC that defines React/MUI integration, form validation behavior, and test coverage, then implement and verify the login page.
