[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# 문제 해결

[게임 세션과 재연결](KO-Session-Workflow) · [오류 번호와 해결 방법](KO-Errors)

## 파일이 실행되지 않습니다

`.csx`로 저장하고 유효성 검사를 실행하여 Roslyn 진단을 수정하세요. 코드는 위에서 아래로 실행됩니다. 클래스 `Program`는 필요하지 않습니다.

## 힌트 없음

C# Scripts IDE에서 파일을 C# 스크립트로 엽니다. Manager의 오프라인 편집기에서도 Roslyn 자동 완성과 유효성 검사를 사용할 수 있습니다.

## 작업이 완료될 때까지 기다리지 마세요.

`WaitAsync`를 사용하고 `Cancellation`를 비동기 작업에 전달합니다. 취소를 지원하기 위해 임의 차단 ​​제3자 호출이 필요하지 않습니다.

## 관리자와 독립형 클라이언트가 다릅니다.

선택한 프로필, 세션 및 설치 디렉터리를 확인하세요. 서로 다른 어셈블리의 실행 파일을 혼합하지 마십시오. [구성](KO-Installation)

<!-- MANAGER-WORKFLOW-REV10 -->

## C# IDE에 캐릭터나 파일이 보이지 않을 때

1. 원하는 ManagerUO 인스턴스에서 IDE를 열고 프로필을 선택합니다. 해당 세션에 C# 모듈 사용 권한이 있는지 확인합니다. 편집기 표시 확인란은 편집기 인터페이스를 제어합니다.
2. 프로필의 Autoload 폴더를 확인합니다. ManagerUO는 프로필마다 불러온 파일 목록을 `Game Manager/ScriptWorkspaces`에 보관합니다. 현재 동작 중인 스크립트와 상태는 실행 목록에 표시됩니다.
3. 캐릭터가 연결되어 있는지 확인합니다. 오프라인 편집기에서도 편집과 컴파일이 가능합니다. 게임 월드에서 작업하려면 활성 게임 세션이 필요합니다.

[프로필 설정](KO-Settings-and-Profiles) · [ManagerUO 세션](KO-Session-Workflow)
