---
description: "Validate that all success criteria for the current step are met"
agent: "code-reviewer"
tools: ['search', 'read', 'execute', 'web', 'todo']
---

# Validate Step Success Criteria

Follow the Workflow Utilities section in [copilot-instructions.md](../copilot-instructions.md) for gh CLI commands.

## Inputs

Step number: ${input:step-number:Step number (REQUIRED, e.g., "5-0", "5-1")}

The step number is **required**. If blank, stop and ask the user for a step number.

## Fetch Step Content

1. Find the main exercise issue:
   ```
   gh issue list --state open
   ```
   Look for the issue with "Exercise:" in the title.

2. Get the issue with comments:
   ```
   gh issue view <issue-number> --comments
   ```

3. Search through the issue body and comments to find **"# Step ${input:step-number}:"**

4. Extract the **Success Criteria** section from that step

## Validate Each Criterion

For each success criterion:

1. **Check the workspace state** — read files, run tests, inspect code
2. **Determine if the criterion is met** — be specific and evidence-based
3. **Record the result** — pass or fail with details

Use the todo tool to track each criterion as a separate item.

## Validation Methods

- **Code exists / file exists**: Use search and read tools to verify
- **Tests pass**: Run `npm test` in the relevant package
- **Lint passes**: Run `npm run lint` if applicable
- **Behavior works**: Check code logic and test coverage

## Report Results

Present a clear summary:

| # | Criterion | Status | Details |
|---|-----------|--------|---------|
| 1 | ...       | ✅ / ❌ | ...     |

- For any **failing** criteria, provide specific guidance on what needs to be done
- For all **passing** criteria, confirm with evidence (test output, file contents, etc.)
- If all criteria pass, inform the user they can proceed to `/commit-and-push`
