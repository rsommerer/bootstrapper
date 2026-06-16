# Agent Log

This folder is the mandatory technical handoff log for agents working in this repository.

The authoritative operating contract is `../AGENTS.md`. This README is a local guide for safe log entries.

## Purpose

The Agent Log helps later agents understand:

- what the task was
- which role the agent used
- which files were read or changed
- which checks or tests ran
- which decisions were made
- which risks remain
- what the next agent should know

The Agent Log is not source data, legal evidence, a substitute for tests, or a place for private excerpts.

## Privacy Rules

Do not write sensitive project content into this folder.

Never include:

- private data excerpts
- source-of-truth data contents
- generated private export contents
- secrets, tokens, credentials, or private keys
- sensitive local source paths unless strictly necessary
- user/customer names, titles, identifiers, or private labels unless strictly necessary for a technical explanation

If unsure, omit or anonymize the information.

## Filename Convention

Create one Markdown file per substantial work section.

File names must be chronological, sortable, and descriptive. Use this exact pattern:

```text
YYYYMMDD_HHMM_role_short-task.md
```

Rules:

- `YYYYMMDD` is the local calendar date.
- `HHMM` is the local 24-hour time when the log entry is created.
- `role` should use the active agent role, for example `planner`, `analyst`, `reviewer`, `implementer`, or `task-operator`.
- `short-task` should be a lowercase kebab-case description.
- Do not use spaces.
- Do not include sensitive project-derived names or labels.

## Log Entry Template

```md
# Agent Log: <Role>

- Date:
- Agent role:
- Task:
- Files read:
- Files changed:
- Files created:
- Commands/checks run:
- Result:
- Git action status:
- Risks or open points:
- Notes for next agent:
- Sensitive data status:
```

## Role Notes

Planner, Analyst, and Repo Reviewer roles should treat the log entry as their only write side effect unless the user explicitly grants broader permissions.

Implementers and Task/Export Operators may write within the project-specific allowed scope and must still add a log entry after substantial work.
