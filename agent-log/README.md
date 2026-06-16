# Agent Log

Agent logs are local handoff artifacts unless explicitly approved for commit. `agent-log/README.md` itself is the only normally commit-ready file in `agent-log/`.

## Filename Format

Use this exact format:

```text
YYYYMMDD_HHMM_role_short-task.md
```

## Allowed Contents

- role
- task
- files read or changed
- checks run
- result
- risks or open points
- sensitive-data status

## Forbidden Contents

- private contents
- real personal data
- secrets or API keys
- large data extracts
- sensitive CSV or source-data contents
- unnecessary copies of file contents
