# Working Memory System

## Purpose

This directory serves as a **working memory** for AI-assisted development. It tracks patterns, decisions, and lessons discovered during development sessions, making them available for future context-aware suggestions.

Think of it as a developer's notebook that both humans and AI can read to understand what has been learned about this codebase over time.

## Two Types of Memory

### Persistent Memory — `.github/copilot-instructions.md`

The main instructions file contains **foundational principles** that rarely change:

- Project architecture and tech stack
- Development workflows (TDD, linting, debugging)
- Testing scope and conventions
- Git workflow and commit conventions

This is the "long-term memory" — stable, high-level guidance that applies to every session.

### Working Memory — `.github/memory/`

This directory contains **discoveries and evolving knowledge**:

- Patterns found while working in the codebase
- Session-by-session summaries of what was accomplished
- Active scratch notes for the current session

This is the "short-term and medium-term memory" — it grows over time as the team learns more about the codebase.

## Directory Structure

```
.github/memory/
├── README.md                      # This file — explains the memory system
├── session-notes.md               # Historical session summaries (committed)
├── patterns-discovered.md         # Accumulated code patterns (committed)
└── scratch/
    ├── .gitignore                 # Ignores all files in scratch/
    └── working-notes.md           # Active session notes (NOT committed)
```

### `session-notes.md` — Historical Session Summaries

- **What it tracks**: Completed session summaries documenting what was accomplished, key findings, and outcomes
- **When to write**: At the end of a development session, summarize key findings from `scratch/working-notes.md`
- **Committed to git**: Yes — this is the historical record of development progress
- **Format**: Append new sessions at the top (newest first)

### `patterns-discovered.md` — Accumulated Code Patterns

- **What it tracks**: Recurring patterns, gotchas, and solutions found in the codebase
- **When to write**: When you discover a pattern that would be useful to remember for future work
- **Committed to git**: Yes — these learnings benefit all future sessions
- **Format**: Structured pattern entries with name, context, problem, solution, and examples

### `scratch/working-notes.md` — Active Session Notes

- **What it tracks**: Current task progress, approach, findings, and blockers
- **When to write**: Continuously during active development
- **Committed to git**: No — the `.gitignore` in `scratch/` prevents this
- **Format**: Free-form notes organized by section
- **Lifecycle**: Overwritten at the start of each session; key findings are summarized into `session-notes.md` before ending

## When to Use Each File

### During TDD Workflow

1. **Start of session**: Note the current task and approach in `scratch/working-notes.md`
2. **While writing tests**: Record any unexpected behaviors or edge cases discovered
3. **After Red-Green-Refactor cycle**: If a pattern emerges (e.g., "mocking strategy for service X"), add it to `patterns-discovered.md`
4. **End of session**: Summarize what was accomplished into `session-notes.md`

### During Linting / Code Quality Workflow

1. **Start**: Note the lint categories being addressed in `scratch/working-notes.md`
2. **While fixing**: Record recurring issues and their fixes
3. **If a pattern emerges**: Document it in `patterns-discovered.md` (e.g., "always use optional chaining for nested API responses")
4. **End**: Summarize the quality improvements in `session-notes.md`

### During Debugging Workflow

1. **Start**: Note the bug symptoms and initial hypothesis in `scratch/working-notes.md`
2. **While investigating**: Track each hypothesis tested and results found
3. **After resolution**: If the root cause reveals a pattern, add it to `patterns-discovered.md`
4. **End**: Summarize the debugging journey and fix in `session-notes.md`

## How AI Reads and Applies These Patterns

When an AI assistant (like GitHub Copilot) works in this repository:

1. **Context loading**: The AI reads `.github/copilot-instructions.md` for foundational guidelines, then checks `.github/memory/` for accumulated knowledge
2. **Pattern matching**: Before suggesting code, the AI checks `patterns-discovered.md` for relevant patterns that apply to the current task
3. **Historical context**: The AI can review `session-notes.md` to understand recent work and avoid duplicating effort or revisiting solved problems
4. **Active session**: During a session, the AI uses `scratch/working-notes.md` to maintain continuity across multiple interactions

This creates a feedback loop: each session builds on the knowledge from previous sessions, making AI assistance progressively more accurate and context-aware.

## Key Distinction: Committed vs Ephemeral

| File | Committed? | Purpose |
|------|-----------|---------|
| `session-notes.md` | Yes | Historical record of completed sessions |
| `patterns-discovered.md` | Yes | Accumulated codebase knowledge |
| `scratch/working-notes.md` | No | Active session workspace (ephemeral) |

The `scratch/` directory acts as a whiteboard — use it freely during work, then distill the important bits into the committed files before ending your session. This keeps the repository clean while preserving valuable learnings.
