---
name: e2e-testing
description: End-to-end testing of user flows through the application. Find bugs, verify critical paths, and generate regression tests. Use when user wants E2E tests, browser testing, flow testing, or mentions "test the app".
---

# E2E Testing

Test user flows end-to-end. Find bugs that unit tests miss. Generate regression tests for every fix.

## Process

### 1. Understand what to test

Ask the user:

- What are the critical user flows? (e.g. "sign up, create a project, invite a member")
- What is the application URL? (for UI testing)
- Are there any known problem areas?
- What authentication is needed? (test user credentials, OAuth flows, etc.)

If the user provides a PR number or issue, fetch it for context about what changed.

### 2. Map the flows

For each critical flow, map the steps a user would take:

```
Flow: User registration
1. Navigate to /signup
2. Fill in email field with valid email
3. Fill in password field with strong password
4. Click "Create Account"
5. Verify redirect to /dashboard
6. Verify welcome message is visible
```

Identify the happy path and at least 2-3 error/edge scenarios per flow:

- Invalid input (empty fields, wrong format)
- Network errors (what happens when the API is down?)
- Auth boundary cases (expired session, unauthorized access)
- Concurrent operations (double-submit, race conditions)

### 3. Explore the codebase

Before writing tests, understand:

- What test framework is already in use? (Playwright, Cypress, Selenium, etc.)
- Where do existing E2E tests live?
- What test utilities and helpers exist?
- What is the test data strategy? (seed scripts, factories, fixtures)
- Are there any test environment configuration requirements?

If no E2E test framework is set up, bootstrap one following the project's existing patterns.

### 4. Write E2E tests

Follow these principles:

**Test behavior, not implementation:**
- Test what the user sees and does, not how the code works internally
- Use accessible selectors (role, label, text) over CSS selectors where possible
- Assert on visible content, not internal state

**Make tests independent:**
- Each test should set up its own data
- Each test should clean up after itself
- Tests should be runnable in any order
- Use `beforeEach`/`afterEach` for setup/teardown, not `beforeAll`

**Cover the critical paths:**
- Happy path for each flow first
- Then error scenarios
- Then edge cases

**Naming convention:**
```
test('user can register with valid credentials', ...)
test('user sees error when registering with duplicate email', ...)
test('user can recover from expired session during checkout', ...)
```

### 5. Run and fix

Run the tests you wrote. Fix any failures:

1. If a test reveals a bug in the application, fix it and re-run
2. If a test is flaky (passes sometimes, fails sometimes), make it more deterministic
3. If a test is testing the wrong thing, rewrite it

Every bug fix should get a corresponding regression test.

### 6. Report findings

Summarize:

**Bugs found:**
- [BUG] <description> — <severity: critical/high/medium/low> — <fix applied or needs human review>

**Tests written:**
- <test file>: <number> tests covering <flows>

**Flaky tests:**
- <test>: <reason for flakiness> — <fix applied>

**Coverage gaps (not tested because):**
- <flow>: <reason> (e.g. "requires third-party OAuth", "needs staging environment")

### Anti-patterns

- Do NOT test internal implementation details — test user-visible behavior
- Do NOT hardcode test data that changes between environments
- Do NOT skip failing tests — fix them or document why they can't be fixed now
- Do NOT write tests that depend on other tests' side effects
- Do NOT test only the happy path — error flows are where bugs hide