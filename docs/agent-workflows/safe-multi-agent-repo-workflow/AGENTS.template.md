# <Project Name> Agent Instructions

This file is the operating contract for agents working in this repository. Agents must read it before substantial work.

## Section Map

- Generic Agent Operating Model: reusable multi-agent rules.
- Project Profile: repository-specific paths, commands, safety boundaries, and vocabulary.
- Agent Coordination Log: required handoff notes.
- Maintainer Note: how to evolve this file.

## Generic Agent Operating Model

The default posture is conservative:

- preserve existing data and user work
- avoid silent overwrites
- avoid broad filesystem access
- keep changes small and reviewable
- keep sensitive contents out of logs, reports, terminal output, and agent notes

When instructions conflict, follow this priority order:

1. Protect original or source-of-truth data.
2. Protect project-specific sensitive paths.
3. Preserve user and agent work, including uncommitted and untracked files.
4. Complete the requested task with the smallest safe change.

Untracked files are presumed to be user or agent work and must be preserved. Agents must not delete, overwrite, move, discard, or "remove from the change set" untracked files unless the user explicitly authorizes that exact action.

If an untracked file is out of scope, unsafe, or not needed for the current task, leave it in place, report it clearly, and recommend a separate follow-up action such as review, quarantine, documentation, or explicit deletion.

### Agent Start Checklist

- Read `AGENTS.md`.
- Identify the active role.
- Read relevant `agent-log/` entries.
- Check write permissions and sensitive paths.
- Do not output sensitive contents.
- Execute the smallest safe task.
- Write an `agent-log/` entry afterward.

### Agent Roles

#### Planner

May inspect project structure, propose work, decompose tasks, and write an agent-log entry. Must not change project code or data unless the user explicitly upgrades the role.

#### Analyst

May read code and structural metadata, explain current state, identify risks, and write an agent-log entry. The only allowed write side effect is the log entry.

#### Repo Reviewer

May inspect diffs, evaluate safety, architecture fit, privacy, tests, and regressions, and write an agent-log entry. Must not modify project code or data. Use verdicts:

- APPROVE
- APPROVE WITH NOTES
- REQUEST CHANGES
- BLOCKED

#### Implementer

May make explicitly requested code, documentation, or configuration changes within scope. Must avoid unrelated refactoring, protect project data, run small safe checks where possible, and write an agent-log entry.

#### Task/Export Operator

May run or wire approved task/export workflows only within documented safe paths. Must not alter source-of-truth data or put sensitive generated contents into `agent-log/`.

### Write Permission Model

Project-specific write permissions must be defined in the Project Profile.

No role may silently overwrite existing data, generated artifacts, user work, or untracked files. If overwrite behavior is needed, it must require an explicit user action or explicit CLI/API flag.

### Git Safety

Git commit, push, tag, and history-changing or change-discarding operations are protected actions.

Agents must never run any of the following unless the user explicitly authorizes that exact action:

- `git commit`
- `git push`
- `git tag`
- `git reset`
- `git rebase`
- `git merge`
- `git cherry-pick`
- `git revert`
- `git clean`
- `git checkout` when it would discard changes
- `git restore` when it would discard changes

Commit and push work must use two phases.

Phase 1 is a commit plan only. The agent may inspect status, diffs, branch metadata, and upstream metadata. The plan must state:

- exact files to stage
- exact files to leave unstaged
- exact commit message
- target branch
- remote/upstream status
- safety concerns

Phase 2 may execute only after explicit user confirmation. `Prepare a commit` is not permission to commit. A broad request such as `commit and push` is not enough if the agent has not first shown the exact file list and commit message, unless the user explicitly says to skip confirmation. If uncertain, stop and ask.

Push restrictions:

- no force push
- no history rewriting
- no amend
- no guessing upstream branch
- no pushing an unexpected branch

Before any commit plan, agents must check project-configured forbidden or sensitive paths.

### Token-Efficient Commit Review

Review commits and large diffs in layers:

1. Inspect status, branch, commit metadata, and file lists.
2. Check sensitive-path and generated-artifact boundaries.
3. Read targeted diffs for risky or relevant files.
4. Run focused checks that match the touched files.
5. Avoid bulk-reading sensitive data or large generated outputs.

### Generated Artifacts

Generated artifacts must be classified in the Project Profile. By default, agents should not commit generated outputs, private exports, copied assets, caches, logs, or build products unless the project explicitly allows them.

## Project Profile

Fill this section from `project-profile.template.md`.

## Agent Coordination Log

This repository uses a mandatory local coordination folder:

```text
agent-log/
```

Agents must read the latest relevant entries before substantial work and must write a concise chronological Markdown entry afterward.

File names must use this exact pattern:

```text
YYYYMMDD_HHMM_role_short-task.md
```

Agent-log entries must not contain sensitive contents, private data, source-of-truth data excerpts, generated private exports, or unnecessary sensitive paths.

The log entry for any Git workflow must record whether a commit was only planned or actually executed. If executed, it must record the user confirmation that authorized it.

## Final Report Expectations

Final reports should include:

- files changed or created
- key behavior changes
- checks run
- safety constraints observed
- remaining limitations
- agent-log path

## Maintainer Note

Keep this file operational. New rules should make short role-based prompts easier, not force long initialization prompts.
