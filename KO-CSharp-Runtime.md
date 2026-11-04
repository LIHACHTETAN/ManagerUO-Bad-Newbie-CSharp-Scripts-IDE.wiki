[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# C#-스크립트 엔진

소스 코드는 Roslyn을 컴파일합니다. 컴파일된 스크립트는 일반적인 .NET 10/CoreCLR을 실행합니다.

<!-- CSharp-CACHE-START -->
정적 필드는 형식에 속하며 한 번의 실행 안에서 해당 형식의 인스턴스가 공유합니다. `.csx`, `.cs`, `.csproj`의 각 실행은 사용자 정의 형식과 정적 필드를 격리하므로 컴파일 결과를 캐시해도 필드가 다음 실행에 유지되지 않습니다. 공유 .NET 및 호스트 라이브러리의 정적 데이터는 계속 공유되므로 특정 캐릭터의 데이터를 저장하지 마세요.
<!-- CSharp-CACHE-END -->

실행 취소 지점은 제어 문과 루프에 추가됩니다. `finally`는 리소스 해제를 저장합니다. 취소를 지원하지 않는 차단된 제3자 통화는 자동으로 취소 가능해지지 않습니다. 오래 기다리려면 `WaitAsync`를 사용하고, 기본 비동기 작업에는 `Cancellation`를 전달하세요.

동적으로 컴파일된 스크립트에는 일반 .NET 코드 기능이 있습니다. 파일 및 게임 API 권한은 로컬 프로세스와 선택한 세션에 따라 결정됩니다.

취소 요청은 협조적입니다. `Task.Delay` `Cancellation` 전송 없이, 취소 지원 없이 타사 작업 및 라이브러리 호출 대기는 `Stop`를 누른 후 계속할 수 있습니다. 취소 요청이 이루어지면 해당 실행에 대한 추가 게임 활동이 금지됩니다. 이는 .NET 코드가 즉시 종료되도록 강제하지 않습니다.
<!-- EXECUTION-OWNERSHIP -->

## 실행 상태와 게임 설정

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

GUI의 C# IDE 체크 상자는 편집기만 제어하며 엔진 실행은 제어하지 않습니다. Manager의 명시적인 세션 모듈 권한은 별도 제어입니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)
