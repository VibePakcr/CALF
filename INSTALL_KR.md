# CALF Harness 설치

[다운로드](DOWNLOADS.md) · [English](INSTALL.md)

1. 운영체제에 맞는 Harness 압축 파일과 릴리즈의 `SHA256SUMS`를 받습니다. 압축을 풀기 전에 파일의 SHA-256을 확인하세요.
2. 압축 파일 전체를 새 폴더에 풉니다. Linux에서는 실행 권한을 유지하도록 `tar -xzf`를 사용하세요.
3. 압축을 푼 폴더에서 macOS·Linux는 `./calf --help`, Windows PowerShell은 `.\calf.exe --help`를 실행합니다.
4. [호스트 연결 안내](HOST_CONNECTIONS_KR.md)에 따라 Codex·Antigravity·로컬 Claude Code를 연결하고 [첫 작업](FIRST_TASK_KR.md)을 시작합니다.

기존 설치를 사용 중이라면 원래 환경에서 `calf task home`을 실행해 기록 위치를 확인하세요. 기록 폴더와 계약, 설정, 기존 작업이 참조하는 런타임을 보관합니다. 자세한 절차는 [업데이트 안내](UPDATE.md)를 참고하세요.
