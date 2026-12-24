# Triage: SCRUM-4 / ZF-2

## Summary

The ticket title says `[fe]: login detail`, but the linked Jira text describes team project/work management onboarding copy for importing work and creating items. It does not specify a login feature, defect, or UI change. The restatement is therefore blocked until the intended login behavior is identified.

## Evidence

- Jira source: `https://krisharingwala.atlassian.net/browse/SCRUM-4` (ticket text is reproduced in `.zerovity/context/CONTEXT.md`).
- The login UI currently renders in `application/views/login.php`, with the form submit handled by `assets/js/script.js`.
- The AJAX endpoint is `User::loginChk()` in `application/controllers/user.php`.
- Credential validation is in `application/models/login_model.php`.
- Successful login sets `log_user` in `application/controllers/user.php` and redirects to `admin`; admin session data is handled in `application/controllers/admin.php`.
- No repository test files for this flow were found by searching for `*test*`; no defect reproduction is possible from the supplied text because no failing behavior is stated.

## Complexity and risk

- **Complexity: M** — A complete implementation could span the login view, JavaScript, controller, model/session behavior, and tests. The supplied ticket does not establish whether it is a UI copy change or an auth-flow change.
- **Risk: high** — This work may change authentication, credential handling, or session behavior. Personal data and account access are in scope. Risk could decrease only after the actual requested behavior is known.

## Gaps

- The Jira body conflicts with the ticket title and contains no login requirement.
- It is unknown what "login detail" means: a login-page change, a defect fix, content copy, or something else.
- No design reference, target route/state, or acceptance scenarios are provided.
- It is unknown whether password hashing, remember-me behavior, invalid-login messaging, or redirect rules should change.

## Recommendation

Stop in INTENT and request clarification. Do not write a spec or change production code until one checked requirement identifies the target behavior and acceptance criteria.
