[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# C#-스크립트 엔진

소스 코드는 Roslyn을 컴파일합니다. 컴파일된 스크립트는 일반적인 .NET 10/CoreCLR을 실행합니다.


준비된 코드는 여러 세션에서 사용할 수 있지만 게임 개체와 인수는 각 실행마다 별도로 전달됩니다. 컴파일 캐시는 문자를 병합하지 않습니다.

실행 취소 지점은 제어 문과 루프에 추가됩니다. `finally`는 리소스 해제를 저장합니다. 취소를 지원하지 않는 차단된 제3자 통화는 자동으로 취소 가능해지지 않습니다. 오래 기다리려면 `WaitAsync`를 사용하고, 기본 비동기 작업에는 `Cancellation`를 전달하세요.

동적으로 컴파일된 스크립트에는 일반 .NET 코드 기능이 있습니다. 파일 및 게임 API 권한은 로컬 프로세스와 선택한 세션에 따라 결정됩니다.

취소 요청은 협조적입니다. `Task.Delay` `Cancellation` 전송 없이, 취소 지원 없이 타사 작업 및 라이브러리 호출 대기는 `Stop`를 누른 후 계속할 수 있습니다. 취소 요청이 이루어지면 해당 실행에 대한 추가 게임 활동이 금지됩니다. 이는 .NET 코드가 즉시 종료되도록 강제하지 않습니다.
