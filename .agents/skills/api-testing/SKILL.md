---
name: api-testing
description: Test API endpoints for correct behavior: validate request/response schemas, error handling, authentication, authorization, and edge cases. Use when user wants API tests, endpoint testing, contract testing, or mentions "test the API".
---

# API Testing

Test API endpoints for correct behavior. Validate contracts, error handling, authentication, and edge cases. Generate regression tests for every fix.

## Process

### 1. Understand the API surface

Ask the user:

- Which endpoints need testing? (specific routes, or "all of them")
- Is there an API specification? (OpenAPI/Swagger, Postman collection, etc.)
- What authentication method is used? (Bearer token, API key, session, OAuth)
- Are there rate limits or quotas to be aware of?
- What is the base URL for testing?

If the user provides a PR number or issue, fetch it for context about what changed.

### 2. Explore the codebase

Before writing tests, understand:

- What test framework is in use? (Jest, Vitest, Pytest, Go testing, etc.)
- Where do existing API tests live?
- What test utilities and helpers exist? (test clients, fixture loaders, auth helpers)
- How is the app started for testing? (in-memory server, Docker, staging environment)
- What is the database setup/teardown strategy?

Map the endpoints from the code:

- Find route definitions
- Identify request/response schemas for each endpoint
- Find middleware chains (auth, validation, rate limiting)
- Understand error handling patterns

### 3. Define test categories

For each endpoint, test across these categories:

#### Contract tests

- Does the endpoint return the expected status code for valid requests?
- Does the response body match the expected schema?
- Are required fields present and of the correct type?
- Are optional fields handled correctly (absent, null, empty)?
- Does the endpoint accept all documented content types?
- Are response headers correct (Content-Type, pagination, CORS)?

#### Error handling tests

- What happens with invalid request bodies? (malformed JSON, wrong types)
- What happens with missing required fields?
- What happens with extra/unknown fields? (should they be ignored or rejected?)
- What happens with values at boundaries? (empty strings, very long strings, negative numbers, zero)
- What happens when required query parameters are missing?
- What happens with invalid path parameters?

#### Authentication tests

- Can the endpoint be accessed without authentication?
- Can the endpoint be accessed with an expired token?
- Can the endpoint be accessed with an invalid token?
- Can the endpoint be accessed with a token for a different user?

#### Authorization tests

- Can a user with insufficient permissions access the endpoint?
- Can a user access another user's resources? (IDOR — Insecure Direct Object Reference)
- Can a user perform actions beyond their role?
- Are admin-only endpoints properly protected?

#### Edge cases

- What happens with concurrent requests? (race conditions)
- What happens with very large payloads? (Do they hit size limits?)
- What happens with special characters in input? (SQL injection, XSS vectors)
- What happens with pagination at the boundaries? (page 0, page beyond last, negative page numbers)
- What happens with duplicate requests? (idempotency)

### 4. Write tests

Follow these principles:

**Test behavior, not implementation:**
- Make requests through the HTTP interface, not by calling handler functions directly
- Assert on response status, body, and headers — not on internal state
- Use the same interface your consumers use

**Make tests independent:**
- Each test should set up its own data
- Each test should clean up after itself
- Tests should be runnable in any order
- Use transactions or database truncation for cleanup

**Test data strategy:**
- Create factories/fixtures for common entities (users, projects, records)
- Use unique identifiers per test run to avoid collisions
- Do NOT share test data between tests

**Naming convention:**
```
test('POST /api/users returns 201 with valid payload', ...)
test('POST /api/users returns 422 with duplicate email', ...)
test('GET /api/users returns 401 without authentication', ...)
test('GET /api/users/:id returns 403 for other users resources', ...)
test('POST /api/orders is idempotent for duplicate requests', ...)
```

### 5. Run and fix

Run the tests you wrote. Fix any failures:

1. If a test reveals a bug in the API, fix it and re-run
2. If a test is flaky, make it more deterministic (check for timing issues, race conditions)
3. If a test is testing the wrong thing, rewrite it

Every bug fix should get a corresponding regression test.

### 6. Report findings

Summarize:

**Bugs found:**
- [BUG] <endpoint>: <description> — <severity> — <fix applied or needs human review>

**Endpoints tested:**
- <method> <path>: <number> tests covering <categories>

**Security issues:**
- <endpoint>: <issue> — <severity>

**Coverage gaps (not tested because):**
- <endpoint>: <reason> (e.g. "requires third-party OAuth flow", "needs staging database")

**Schema inconsistencies:**
- <endpoint>: <what the code does vs what the spec says>

### Anti-patterns

- Do NOT test internal functions directly — go through the HTTP interface
- Do NOT skip authentication tests — they are the most critical
- Do NOT use production credentials in test files
- Do NOT write tests that depend on other tests' data — each test is independent
- Do NOT test only the happy path — error handling is where security bugs hide