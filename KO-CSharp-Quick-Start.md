[Українська](CSharp-Quick-Start) · [Русский](RU-CSharp-Quick-Start) · [English](EN-CSharp-Quick-Start) · [Deutsch](DE-CSharp-Quick-Start) · [Français](FR-CSharp-Quick-Start) · [Italiano](IT-CSharp-Quick-Start) · [Español](ES-CSharp-Quick-Start) · [繁體中文](ZH-TW-CSharp-Quick-Start) · [日本語](JA-CSharp-Quick-Start) · [한국어](KO-CSharp-Quick-Start)

# 첫 번째 C#-스크립트

1. 전체 버전 또는 선택한 관리자 세션에서 C# Scripts IDE를 엽니다.
2. 파일을 생성하고 확장자 `.csx`로 저장합니다.
3. Validate를 통해 파일을 확인한 후 Run을 통해 실행합니다.

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

코드는 위에서 아래로 실행됩니다. 클래스 `Program` 또는 메소드 `Main`를 생성할 필요가 없습니다. 관리자 목록의 `Main` 이름은 파일 실행 지점을 나타냅니다.

`UO`는 현재 세션의 문자를 나타냅니다. `WaitAsync` 취소 가능한 대기를 수행합니다. `Args`에는 시작 인수가 포함되어 있습니다. `Cancellation` – 토큰을 중지합니다.

일시 중지하면 진행 상태가 유지됩니다. 중지하면 제어된 실행 지점에서 스크립트가 종료됩니다. 편집기를 닫는 것과 스크립트를 중지하는 것은 다른 작업입니다.

[예](KO-Examples-and-Recipes) · [AutoLoad](KO-AutoLoad-and-Macros)
