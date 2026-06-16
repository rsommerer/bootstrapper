# Project Profile Template

Fill this out before agents make substantive changes.

## Project Basics

- Project name:
- Project purpose:
- Primary language/framework:
- Runtime/package manager:
- Main entry points:
- Default branch:
- Commit message convention:

## Safety Boundaries

- Sensitive paths:
- Generated paths:
- Protected data files:
- Disallowed paths:
- Files that should never be committed:
- Files that may be written only by approved workflows:
- Source-of-truth data:
- Private export/output locations:

## Allowed Write Targets

- Agent-log path:
- Code paths agents may edit by role:
- Documentation paths agents may edit by role:
- Generated outputs allowed during tests:
- Temporary/cache paths:

## Commands

- Test commands:
- Build commands:
- Lint commands:
- Typecheck commands:
- Format commands:
- Safe dry-run commands:

## Role-Specific Additions

- Planner:
- Analyst:
- Repo Reviewer:
- Implementer:
- Task/Export Operator:

## Project Vocabulary

- Preferred user-facing terms:
- Internal terms that should not leak into UI:
- Domain terms requiring care:

## Special Safety Risks

- Privacy risks:
- Data-loss risks:
- External system risks:
- Migration risks:
- Generated artifact risks:

## Approved Workflows

Document any workflow that may write protected or generated paths. Include required confirmations, dry-run behavior, overwrite behavior, and rollback/snapshot expectations.
