# Harness에서 첫 작업 시작하기

[설치](INSTALL_KR.md) · [English](FIRST_TASK.md)

1. [호스트 연결 안내](HOST_CONNECTIONS_KR.md)에 따라 에이전트를 연결하고 테스트가 동작하는 작은 프로젝트에서 새 세션을 시작합니다.
2. 에이전트에 작은 작업을 맡깁니다. 원하는 결과와 변경 범위, 실행할 프로젝트 검사를 알려주세요.
3. 변경 내용과 기록된 검증 결과를 확인합니다. 다른 도구에서 기록을 조회하려면 [작업 프로토콜](WORK_PROTOCOL_KR.md) 또는 [SDK 작업 예제](sdk/examples/tasks.py)를 참고하세요.

터미널에서 Codex를 사용하려면 Harness 압축을 푼 폴더에서 기존 Codex 로그인을 확인한 뒤 작업을 실행하세요. 지원되는 검사가 있는 프로젝트 경로를 지정하세요.

```sh
./calf task connect codex
./calf task run /absolute/project "Fix the invoice rounding bug and run the project tests"
./calf task list
```

Windows PowerShell에서는 `./calf` 대신 `.\calf.exe`를 사용하세요.
