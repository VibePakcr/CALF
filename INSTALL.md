# Install CALF Harness

[Downloads](DOWNLOADS.md) · [한국어](INSTALL_KR.md)

1. Download the Harness archive for your platform and the release's `SHA256SUMS`. Verify the archive's SHA-256 before extracting it.
2. Extract the entire archive into a new directory. On Linux, use `tar -xzf` to retain executable permissions.
3. From the extracted folder, run `./calf --help` on macOS or Linux, or `.\calf.exe --help` in PowerShell.
4. Follow the [host connection guide](HOST_CONNECTIONS.md) for Codex, Antigravity or local Claude Code, then try a [first task](FIRST_TASK.md).

For an existing installation, run `calf task home` in the existing environment to locate the records home. Keep that directory, contracts, settings and pinned runtimes. See the [update guide](UPDATE.md).
