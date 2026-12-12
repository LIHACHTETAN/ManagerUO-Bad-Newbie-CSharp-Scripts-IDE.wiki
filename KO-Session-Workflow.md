[Українська](Session-Workflow) · [Русский](RU-Session-Workflow) · [English](EN-Session-Workflow) · [Deutsch](DE-Session-Workflow) · [Français](FR-Session-Workflow) · [Italiano](IT-Session-Workflow) · [Español](ES-Session-Workflow) · [繁體中文](ZH-TW-Session-Workflow) · [日本語](JA-Session-Workflow) · [한국어](KO-Session-Workflow)

# Manager 세션으로 작업하기

V70.0.2 Rev 11

Manager에서는 연결 전에 선택한 스크립트를 시작할 수 있습니다. 게임 세계의 명령에는 연결이 필요합니다. `UO.Connect()`는 저장된 프로필 설정으로 비동기 연결을 시작합니다. 게임 명령 전에는 `UO.Connected()`로 연결을 확인하세요.

게임 창은 별도의 프로세스에서 실행됩니다. 창이 닫히거나 응답하지 않아도 연결과 스크립트는 세션에 남습니다. 새 창은 현재 게임 세계와 컨테이너 상태를 받습니다. 서버 대화창은 다시 열어야 할 수 있습니다.

연결이 끊겼을 때 `UO.SetPauseScriptOnDisconnectStatus(1)`을 사용하면 제어 지점에서 일시 정지하고 재연결 뒤 계속 실행할 수 있습니다. Manager에서 세션을 종료하면 해당 스크립트도 중지됩니다.

프로필 목록, 설정, 스크립트 작업 목록은 보통 프로그램 옆 `Game Manager`에 저장됩니다. 관리되는 클라이언트는 `Data/Client`와 `Data/Profiles`를 사용합니다. 개인 스크립트 파일은 따로 백업하세요.

<!-- MANAGER-WORKFLOW-REV10 -->

## ManagerUO 인스턴스와 세션 유지

열린 ManagerUO 인스턴스마다 해당 프로필을 실행하는 SessionHost가 있습니다. 같은 데이터 폴더를 사용하는 인스턴스는 저장된 프로필 목록과 설정을 공유합니다. 연결, 게임 월드, 실행 중인 스크립트는 시작한 인스턴스에 속합니다. 게임 창을 닫아도 세션은 계속됩니다. 프로필을 중지하면 해당 세션과 스크립트가 종료됩니다.

## 그룹 연결 및 다시 연결

그룹 전체 연결은 현재 필터에 가려진 프로필도 포함합니다. ManagerUO는 이미 활성 상태인 프로필을 건너뛰고 나머지를 연결한 뒤 그룹 결과를 표시합니다. 한 프로필이 실패해도 다른 요청은 계속 처리됩니다.

자동 재연결은 프로필별로 설정합니다. 대기 시간은 1~3600초이며 서버에서 더 오래 기다리도록 요구할 수 있습니다. 일시적인 연결 오류나 연결 끊김이 발생하면 다시 시도할 수 있습니다. 계정 또는 프로토콜 오류는 설정을 수정한 뒤 다시 연결하세요. 수동으로 연결을 끊으면 대기 중인 시도가 취소됩니다.

연결과 스크립트 일시 정지는 별도로 제어합니다. `UO.SetPauseScriptOnDisconnectStatus(1)`은 현재 실행을 검사 지점에서 일시 정지하고 연결이 복구되면 이어서 실행합니다. 일시 정지를 끄면 오프라인 작업이 계속될 수 있습니다. 게임 월드에서 작업하기 전에 `UO.Connected()`를 확인하세요.

[설정과 프로필](KO-Settings-and-Profiles) · [IDE 문제 해결](KO-Troubleshooting)

[Errors](KO-Errors) · [API](KO-Runtime-API-Manual)
