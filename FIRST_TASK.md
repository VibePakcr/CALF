# Your first Harness task

[Install](INSTALL.md) · [한국어](FIRST_TASK_KR.md)

1. Connect your agent through the [host guide](HOST_CONNECTIONS.md) and start a new session in a small project with working tests.
2. Give the agent a small task. State the expected result, the scope of changes and the project check it should run.
3. Review the changes and recorded verification results. Use the [work protocol](WORK_PROTOCOL.md) or the [SDK task example](sdk/examples/tasks.py) to query task records from another tool.

For a terminal-only Codex session, verify the existing Codex login and run the task from the extracted Harness directory. Use the path to a project with supported checks.

```sh
./calf task connect codex
./calf task run /absolute/project "Fix the invoice rounding bug and run the project tests"
./calf task list
```

On Windows PowerShell, use `.\calf.exe` in place of `./calf`.
