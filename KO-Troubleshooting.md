[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# 문제 해결

[게임 세션과 재연결](KO-Sessions-and-Reconnect) · [오류 번호와 해결 방법](KO-Errors)

## 파일이 실행되지 않습니다

`.csx`로 저장하고 유효성 검사를 실행하여 Roslyn 진단을 수정하세요. 코드는 위에서 아래로 실행됩니다. 클래스 `Program`는 필요하지 않습니다.

## 힌트 없음

C# Scripts IDE에서 파일을 C# 스크립트로 엽니다. Manager의 오프라인 편집기에서도 Roslyn 자동 완성과 유효성 검사를 사용할 수 있습니다.

## 작업이 완료될 때까지 기다리지 마세요.

`WaitAsync`를 사용하고 `Cancellation`를 비동기 작업에 전달합니다. 취소를 지원하기 위해 임의 차단 ​​제3자 호출이 필요하지 않습니다.

## 관리자와 독립형 클라이언트가 다릅니다.

선택한 프로필, 세션 및 설치 디렉터리를 확인하세요. 서로 다른 어셈블리의 실행 파일을 혼합하지 마십시오. [구성](KO-Installation)
