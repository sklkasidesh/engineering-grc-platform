---
name: refactor-plan-to-issue
description: Create a detailed refactor plan with tiny commits via user interview, then file it as a GitHub issue. Use when user wants to plan a refactor, create a refactoring RFC, or break a refactor into safe incremental steps.
---

This skill will be invoked when the user wants to create a refactor plan. You should go through the steps below. You may skip steps if you don't consider them necessary.

## Process

### 1. Understand the problem

Ask the user for a long, detailed description of the problem they want to solve and any potential ideas for solutions. Understand:

- What is painful about the current code?
- What changes are becoming hard because of the current structure?
- What bug or incident triggered this refactor?
- What is the desired end state?

### 2. Explore the codebase

Explore the repo to verify their assertions and understand the current state of the codebase. Specifically:

- Find all files and modules that will be affected
- Understand the current dependency graph
- Check for existing tests in this area
- Identify which parts have the most churn or complexity

### 3. Consider alternatives

Ask whether they have considered other options, and present other options to them. A refactor is not always the answer — sometimes a smaller change, a configuration change, or a different abstraction solves the problem with less risk.

Present at least 2-3 approaches with trade-offs.

### 4. Interview about implementation

Interview the user about the implementation. Be extremely detailed and thorough:

- What is the smallest first step that leaves the codebase in a working state?
- Which modules need to change and in what order?
- What new interfaces need to be introduced?
- What can be done incrementally vs what requires a big bang?
- Are there any constraints on when this can be deployed?

### 5. Hammer out the exact scope

Work out what you plan to change and what you plan NOT to change. Be explicit:

- Files/modules that will be modified
- Files/modules that will be created
- Files/modules that are explicitly out of scope
- Behavior that must be preserved (compatibility requirements)
- Behavior that can change (intentional improvements)

### 6. Check test coverage

Look in the codebase to check for test coverage of this area. If there is insufficient test coverage, ask the user what their plans for testing are.

Before refactoring, you need confidence that existing behavior won't break. If tests are thin:

- Recommend adding characterization tests before the refactor
- Include test-writing steps in the commit plan

### 7. Break into tiny commits

Break the implementation into a plan of tiny commits. Remember Martin Fowler's advice to "make each refactoring step as small as possible, so that you can always see the program working."

Rules for commits:

- Each commit must leave the codebase in a fully working state
- Each commit should be independently revertable
- Each commit should do one logical thing
- Prefer 10 small commits over 3 large ones
- Add tests BEFORE refactoring (characterization tests)
- Add types/interfaces first, then migrate callers, then remove old code

### 8. Create the GitHub issue

Use the following template for the issue description:

<refactor-plan-template>

## Problem Statement

The problem that the developer is facing, from the developer's perspective.

## Solution

The solution to the problem, from the developer's perspective.

## Commits

A LONG, detailed implementation plan. Write the plan in plain English, breaking down the implementation into the tiniest commits possible. Each commit should leave the codebase in a working state.

1. **Add characterization tests for X** — Write tests that document current behavior of X, so we can verify nothing breaks during the refactor.
2. **Extract interface Y from module Z** — Create a new interface Y that captures the contract of Z. Both old and new implementations can coexist.
3. ...

## Decision Document

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this refactor.

## Further Notes (optional)

Any further notes about the refactor.

</refactor-plan-template>