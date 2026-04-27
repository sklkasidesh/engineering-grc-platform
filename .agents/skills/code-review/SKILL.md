---
name: code-review
description: Pre-landing code review that finds bugs CI misses, checks security, flags completeness gaps, and auto-fixes obvious issues. Use when user wants a code review, asks to review a PR, or mentions "review my code".
---

# Code Review

Find the bugs that pass CI but blow up in production. Auto-fix the obvious ones. Flag completeness gaps.

## Process

### 1. Gather context

Determine what to review:

- If the user provides a branch name: `git diff main...<branch>`
- If the user provides a PR number: `gh pr diff <number>`
- If the user provides file paths: read those files
- If no target specified: `git diff main...HEAD` or ask what to review

Read the full diff. Then read the surrounding context for each changed file — not just the diff lines, but the file headers, imports, and sibling functions.

### 2. Understand intent

Before judging code, understand what it's trying to do:

- Read the PR description or commit messages
- Check linked issues for acceptance criteria
- Understand the feature the code implements

### 3. Review categories

Review each change across these categories, in order of severity:

#### Critical — Will cause failures

- Logic errors that violate the stated intent
- Race conditions and concurrency bugs
- Null/undefined access without guards
- Off-by-one errors in loops and boundaries
- Missing error handling that will crash at runtime
- Incorrect control flow (wrong branch conditions, missing breaks)
- Data loss scenarios (overwrites without backup, destructive operations without confirmation)

#### High — Security and data integrity

- SQL injection, XSS, or other injection vulnerabilities
- Authentication or authorization bypasses
- Secrets or credentials in code
- Missing input validation on public-facing endpoints
- Insecure data handling (plaintext storage, missing encryption)
- Unsafe deserialization
- CORS misconfiguration
- Missing rate limiting on sensitive operations

#### Medium — Completeness gaps

- Missing edge case handling (empty arrays, null responses, zero values)
- Features referenced in the PR description but not implemented
- TODO comments that are actually required for the feature
- Missing tests for the core logic
- Inconsistent error responses (some paths return errors, others silently fail)
- Hardcoded values that should be configuration

#### Low — Quality and maintainability

- Dead code or unreachable branches
- Overly complex logic that could be simplified
- Inconsistent naming or style compared to the rest of the codebase
- Missing or unclear comments on non-obvious logic
- Performance concerns for high-traffic paths

### 4. Auto-fix obvious issues

For issues that have a clear, unambiguous fix:

1. Fix the issue directly
2. Commit with a message like `fix(review): <short description>`
3. Report what you fixed

Rules for auto-fixing:
- Only fix if there is ONE clearly correct solution
- Only fix if the fix is small (under 20 lines)
- Only fix if you are 100% confident the fix is correct
- When in doubt, flag instead of fix

### 5. Flag everything else

For issues that require judgment, human decision, or architectural changes:

Present findings as a numbered list with:

- **Category**: Critical / High / Medium / Low
- **File**: which file(s) are affected
- **Issue**: what's wrong, in plain language
- **Impact**: what could go wrong if this ships
- **Suggestion**: how to fix it, if you have an idea

Group findings by category (critical first), not by file.

### 6. Summarize

End with a clear verdict:

- **Approve** — No critical or high findings. Minor issues flagged.
- **Request changes** — Critical or high findings that must be fixed before merge.
- **Needs discussion** — Findings that require a human architectural or design decision.