---
description: "Execute instructions from the current GitHub Issue step"
agent: "tdd-developer"
tools: ['search', 'read', 'edit', 'execute', 'web', 'todo']
---

# Execute Step from GitHub Issue

Follow the Workflow Utilities and Git Workflow sections in [copilot-instructions.md](../copilot-instructions.md) for gh CLI commands and conventions.

## Step Discovery

Issue number: ${input:issue-number:Issue number (leave blank to auto-detect)}

1. If the issue number was provided, use it directly
2. If blank, find the exercise issue:
   ```
   gh issue list --state open
   ```
   Look for the issue with "Exercise:" in the title and use that issue number.

## Fetch Step Instructions

1. Get the full issue with comments:
   ```
   gh issue view <issue-number> --comments
   ```
2. Parse the **latest step** instructions from the issue comments
3. Identify all `:keyboard: Activity:` sections — these are the tasks to execute

## Execute Activities

For each `:keyboard: Activity:` section in the step:

1. Read and understand what the activity requires
2. Use the todo tool to track each activity as a separate task
3. Execute each activity systematically, following TDD principles:
   - **Backend changes**: Write Jest + Supertest tests FIRST, then implement
   - **Frontend changes**: Write React Testing Library tests FIRST, then implement
4. Run tests after each activity to verify correctness
5. Mark each activity complete before moving to the next

## Testing Constraints

- Use ONLY existing test infrastructure: Jest (backend), React Testing Library (frontend)
- **DO NOT** install or suggest Playwright, Cypress, Selenium, or any e2e framework
- **DO NOT** suggest browser automation tools
- For full UI flows, recommend manual browser testing

## After Completion

- **DO NOT** commit or push changes — that is handled by `/commit-and-push`
- Summarize what was completed
- Inform the user to run `/validate-step` to verify success criteria
