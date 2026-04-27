---
name: issue-to-code
description: Implement a GitHub issue as working code with atomic commits and verification. Use when user wants to implement a feature, fix a bug from an issue, or turn an issue into code.
---

# Issue to Code

Take a GitHub issue and implement it as working code with atomic commits and built-in verification.

## Process

### 1. Understand the issue

Fetch the issue with `gh issue view <number>` (with comments). Read it carefully.

If the issue references a parent PRD, fetch that too for full context.

Identify:
- What needs to be built (the vertical slice)
- Acceptance criteria
- Dependencies on other issues
- User stories addressed

Ask the user to clarify anything ambiguous before starting.

### 2. Explore the codebase

Understand the current state before writing any code:

- Find related existing code and patterns
- Identify integration points
- Check for existing tests covering this area
- Understand the project's conventions (naming, file structure, testing approach, lint/format rules)

Use search tools extensively. Read neighboring files to understand patterns.

### 3. Plan the implementation

Before writing code, create a brief implementation plan:

- List the files you will create or modify
- Identify the order of changes (schema first, then models, then API, then UI, then tests)
- Note any edge cases from the acceptance criteria
- Decide which existing patterns to follow

Share this plan with the user. Get confirmation before proceeding.

### 4. Implement in atomic commits

Follow tracer-bullet vertical slicing:

1. **Schema/migrations first** — if the feature requires data changes, create those first
2. **Core logic** — implement the business logic behind a simple interface
3. **API/surface layer** — wire up the public interface (REST endpoints, UI components, CLI commands)
4. **Tests** — write tests that verify the acceptance criteria

Rules:
- One logical change per commit
- Each commit should leave the code in a working state
- Write tests that verify the acceptance criteria from the issue
- Run the test suite after each commit to ensure nothing is broken
- Follow existing codebase conventions (naming, structure, style)

### 5. Verify against acceptance criteria

After implementation, go through each acceptance criterion from the issue:

- [ ] Does the code satisfy this criterion?
- [ ] Is there a test that proves it?
- [ ] Does that test pass?

If any criterion is not met, implement the missing piece before proceeding.

### 6. Run quality checks

Before finishing, run all quality tools available in the project:

- Lint checks (e.g. `npm run lint`, `ruff`, etc.)
- Type checks (e.g. `npm run typecheck`, `mypy`, etc.)
- Full test suite
- Build verification (e.g. `npm run build`, `cargo build`, etc.)

Fix any issues found.

### 7. Create a pull request

If the issue doesn't already have an associated branch, create one and push your commits:

```bash
git checkout -b issue-<number>-<short-description>
git push -u origin issue-<number>-<short-description>
```

Create a PR that references the issue:

```bash
gh pr create --title "<type>(<scope>): <description>" --body "$(cat <<'EOF'
Closes #<number>

## What

<summary of what this PR does>

## How

<summary of the approach>

## Testing

- <list of tests added or modified>
- All acceptance criteria verified
EOF
)"
```

### Anti-patterns

- Do NOT implement everything then commit once — use atomic commits
- Do NOT skip the exploration phase — understanding existing patterns prevents inconsistent code
- Do NOT ignore failing tests — fix them before proceeding
- Do NOT add features not in the issue — stay in scope
- Do NOT hard-code configuration that should be environment-specific