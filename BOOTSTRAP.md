# Bootstrap Guide

## Purpose

This repository provides a safe multi-agent project bootstrap structure. It establishes Git safety rules, role separation, local handoff logs, review flow, and separate commit and push phases before project-specific domain work begins.

## Included Files

- `.gitignore`
- `AGENTS.md`
- `START-PROMPT.md`
- `project-profile.md`
- `agent-log/README.md`
- `docs/agent-workflows/safe-multi-agent-repo-workflow/`

## First Steps In A New Project

- Copy the template files into the new repository.
- Rename and fill project-specific titles.
- Fill `project-profile.md`.
- Define sensitive paths, generated paths, protected data files, allowed write targets, and test commands.
- Run an initial read-only repository audit before implementation work.

## Agent Workflow

Use an Analyst before implementation when the repository structure or risk boundaries are unclear. The Implementer works only within the approved scope. The Repo Reviewer reviews after implementation for safety, correctness, privacy, and readiness.

For Git work, the Commit Plan Agent creates an exact staging plan before any commit action. The Commit Executor stages and commits only explicitly approved files. Push is always separate and explicit.

## Safety Checklist

- No secrets.
- No private data.
- No unverified CSV or sample data.
- No `.DS_Store`.
- No local agent logs except `agent-log/README.md`.
- No generated outputs unless explicitly approved.

## Optional Example Data

Example data must be synthetic or sanitized before commit. If that status is uncertain, leave the data uncommitted and document the open point.

## Before First Project Commit

- Run `git status --short --branch`.
- Inspect untracked files.
- Verify `.gitignore`.
- Verify no sensitive data or local artifacts are included.
- Commit only the clean baseline.
