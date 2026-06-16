# Safe Multi-Agent Repo Workflow

This directory contains a reusable agent workflow template for repositories that use multiple AI agents or agent roles.

It separates generic operating rules from project-specific safety boundaries. Copy the templates into another repository, then fill out the project profile before asking agents to work there.

## Files

- `AGENTS.template.md`: generic agent operating contract.
- `agent-log.README.template.md`: reusable coordination log guide.
- `project-profile.template.md`: project-specific safety/profile placeholders.
- `prompts/`: short reusable prompt starters for common roles and Git planning.

## Reuse Steps

1. Copy `AGENTS.template.md` to the target repository as `AGENTS.md`.
2. Copy `agent-log.README.template.md` to `agent-log/README.md`.
3. Fill out `project-profile.template.md` or paste its completed content into the project-specific section of `AGENTS.md`.
4. Define sensitive paths, generated paths, protected data files, allowed write targets, and test commands before implementation work starts.
5. Keep project-specific vocabulary and domain rules out of the generic workflow unless they apply to every project using the template.

## Design Principles

- Roles define permissions.
- Logs preserve handoff context.
- Sensitive paths are configured per project.
- Untracked files are presumed to be user or agent work.
- Git commit/push is protected and requires a two-phase plan-confirm workflow.
- Reviews should be token-efficient: inspect metadata first, then targeted diffs and files.
