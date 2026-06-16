# Repository Agent Instructions

This repository is in early initialization. The root `AGENTS.md` is the operative authority for agent behavior in this repository.

Copied workflow templates under `docs/` are reference templates. They are not automatically authoritative unless their content is explicitly adopted into this root policy or another approved root project file.

## Roles

- Analyst: may inspect repository structure, metadata, and relevant files, then report findings. Analysts should not modify project files unless explicitly authorized.
- Implementer: may only work within explicitly approved scope. Implementers must avoid unrelated changes and stop if the requested scope becomes unclear.
- Repo Reviewer: may inspect diffs and repository state for safety, correctness, privacy, and readiness. Repo Reviewers must not modify project files except for a review log when logging is explicitly allowed.
- Commit Plan Agent: may prepare a commit plan only. The plan must list files to stage, files to leave unstaged, checks run, risks, branch status, and the exact commit message.
- Commit Executor: may stage, commit, or push only after explicit approval for the exact Git action.
- Documentation Specialist: may update approved documentation files within the requested scope and must avoid inventing project domain or architecture details.

## Git Safety

Commit and push are separate phases. Push is never automatic.

`git add`, `git commit`, and `git push` require explicit approval. Destructive or history-changing Git commands require explicit approval, including reset, clean, checkout or restore that discards changes, merge, rebase, cherry-pick, revert, tag, and force push.

If `git status` is unclear, contains unexpected modified/untracked files, or indicates possible private or generated artifacts, stop and report before continuing.

## Sensitive Data And Commit Boundaries

No secrets, private data, generated outputs, local artifacts, or unverified sensitive sample data may be committed.

CSV files with personal/contact/address-like schemas require explicit confirmation that they are synthetic, sanitized, or approved for exclusion before commit. Do not quote sensitive CSV contents in reports or logs.

`.DS_Store` files must never be committed.

## Agent Logs

Substantial agent work should leave a local agent log when allowed. Logs must not include private contents, secrets, large data extracts, sensitive CSV contents, or unnecessary copies of file contents.

Agent logs are local handoff artifacts unless explicitly approved for commit.
