# Secure Coding Review – Django Task Manager

## 1. Project Overview

**Project:** Django Task Manager
**Framework:** Django 5.2.20
**Language:** Python
**Database:** SQLite
**Security Review:** CodeAlpha Cybersecurity Internship

The purpose of this review was to examine the application's source code and identify potential security weaknesses in authentication, authorization, input handling, API access and configuration.

## 2. Scope of Review

The following areas were reviewed:

- Django security settings
- Authentication and registration
- User authorization and task ownership
- REST API security
- Input validation
- CSRF protection
- HTML template rendering
- Environment variable handling
- Dependency configuration
- Automated security tests

## 3. Security Controls Identified

| Security Control | Observation |
|---|---|
| Secret key | Loaded from environment variables |
| Debug mode | Defaults to False |
| CSRF protection | Django CSRF middleware and form tokens enabled |
| Password validation | Django password validators configured |
| Authentication | Login required for protected dashboard |
| Authorization | Task queries restricted to the logged-in user |
| API authentication | IsAuthenticated permission configured |
| HTTP methods | Task modification views require POST |
| XSS protection | Django template auto-escaping used |
| Secret management | `.env` excluded through `.gitignore` |

## 4. Audit Findings and Recommendations

### SC-01: Nullable Task Ownership

**Severity:** Low – Improvement recommended

The Task model allows the user field to contain NULL values.

**Recommendation:** Review existing records and enforce non-null ownership to prevent ownerless tasks.

### SC-02: Environment File Ignore Coverage

**Severity:** Low – Improvement recommended

The `.gitignore` excludes `.env`, but additional environment-specific files could be excluded.

**Recommendation:** Add `.env.*` while retaining `.env.example`.

### SC-03: Duplicate Authentication Decorator

**Severity:** Informational

The dashboard view contains a duplicate `login_required` decorator.

**Recommendation:** Remove the unnecessary duplicate decorator.

### SC-04: API Authentication Configuration

**Severity:** Medium – Configuration review

The REST API supports Session Authentication and Basic Authentication.

**Recommendation:** Confirm Basic Authentication is necessary and ensure production API communication uses HTTPS.

### SC-05: API Security Test Coverage

**Severity:** Low – Test improvement

Additional tests were required to verify that one authenticated user cannot update or delete another user's tasks through the API.

**Recommendation:** Maintain automated tests for cross-user API access.

### SC-06: Login Rate Limiting

**Severity:** Medium – Additional control recommended

No explicit login rate-limiting mechanism was identified in the reviewed code.

**Recommendation:** Consider rate limiting repeated login attempts to reduce brute-force risks.

## 5. Automated Security Testing

The Django automated test suite was executed using:

```bash
python manage.py test tasks
```

**Final test results:**

- Total tests: 12
- Passed: 12
- Failed: 0
- System check: No issues identified

Additional tests were implemented to verify protection against unauthorized API updates and deletions.

## 6. Tools and Technologies

- Python
- Django
- Django REST Framework
- SQLite
- Visual Studio Code
- Django Automated Testing Framework
- Git and GitHub

## 7. Conclusion

The security review identified several existing security controls, including authentication, user-specific task access, CSRF protection, password validation and API permission checks.

The automated test suite passed all 12 tests, including additional API authorization tests.

Some configuration and security improvements were identified for further consideration.

This review was limited to the supplied source code and automated tests. It does not represent a full penetration test or guarantee that the application is free from vulnerabilities.

**Project:** Django Task Manager
**Review:** CodeAlpha Secure Coding Review