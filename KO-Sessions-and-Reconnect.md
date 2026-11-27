[Українська](Sessions-and-Reconnect) · [Русский](RU-Sessions-and-Reconnect) · [English](EN-Sessions-and-Reconnect) · [Deutsch](DE-Sessions-and-Reconnect) · [Français](FR-Sessions-and-Reconnect) · [Italiano](IT-Sessions-and-Reconnect) · [Español](ES-Sessions-and-Reconnect) · [繁體中文](ZH-TW-Sessions-and-Reconnect) · [日本語](JA-Sessions-and-Reconnect) · [한국어](KO-Sessions-and-Reconnect)

# 게임 세션과 재연결

V65.0.3 변경 사항.

## 오프라인 Play

C#이 활성화된 프로필을 선택하고 스크립트 목록에서 파일을 불러옵니다. 파일 행에서 **Play**를 누르면 초기 코드를 오프라인에서 실행할 수 있습니다. 게임 세계가 필요한 동작에는 프로필을 연결하거나 스크립트에서 `UO.Connect()`를 호출합니다. 연결은 비동기로 진행됩니다. 게임 내 동작을 수행하기 전에 `UO.Connected()`를 확인합니다.

## 게임 창

**게임 클라이언트 열기**는 연결된 캐릭터의 현재 세계를 별도 그래픽 프로세스에 표시합니다. 창이 닫히거나 멈춰도 연결과 스크립트는 세션에 남습니다. 창을 다시 열 때는 현재 상태를 사용하며 재생 기록을 누적하지 않습니다. 이전에 열었던 서버 대화창은 다시 열어야 할 수 있습니다.

## 연결이 끊긴 경우

자동 재연결이 켜져 있으면 프로필의 대기 시간이 적용됩니다. 기존 스크립트 실행은 유지됩니다. `UO.SetPauseScriptOnDisconnectStatus(1)`을 설정한 스크립트는 연결이 복원되면 계속 실행됩니다. 수동으로 서버 연결을 끊으면 세션은 오프라인으로 유지되고 자동 재시도가 중지됩니다. **세션 종료**는 세션과 스크립트를 멈춥니다.

## 캐릭터 선택과 생성

수동으로 접속할 때 Manager에서 캐릭터를 고릅니다. 서버가 허용하는 경우 **캐릭터 생성**에 가능한 옵션이 표시됩니다. Manager는 서버의 확인을 기다립니다.

## 오류 번호

메시지에 표시된 번호를 오류 안내에서 찾을 수 있습니다. 진단 ID는 로컬 보고서에서 특정 이벤트를 식별합니다.

## 데이터 저장 위치

프로필 목록, 설정, 스크립트 작업 목록은 보통 프로그램 옆 `Game Manager`에 저장됩니다. 관리되는 클라이언트는 `Data/Client`와 `Data/Profiles`를 사용합니다. 개인 스크립트 파일은 따로 백업하세요.

[오류 번호와 해결 방법](KO-Errors)
