[Українська](API-UO-GumpAutoTextEntry) · [Русский](RU-API-UO-GumpAutoTextEntry) · [English](EN-API-UO-GumpAutoTextEntry) · [Deutsch](DE-API-UO-GumpAutoTextEntry) · [Français](FR-API-UO-GumpAutoTextEntry) · [Italiano](IT-API-UO-GumpAutoTextEntry) · [Español](ES-API-UO-GumpAutoTextEntry) · [繁體中文](ZH-TW-API-UO-GumpAutoTextEntry) · [日本語](JA-API-UO-GumpAutoTextEntry) · [한국어](KO-API-UO-GumpAutoTextEntry)

# UO.GumpAutoTextEntry

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.

## 매개변수

- `TextEntryID` - int - 해당 유형 요소의 정확한 ID. 이것은 인덱스도 아니고 GumpID도 아니고 serial 창이 아닙니다. 0는 첫 번째 요소를 대체하지 않는 일반적인 ID입니다.
- `Value` - string - 지우기 위한 빈 줄을 포함한 필드 텍스트입니다. 필드 자체의 길이 및 허용되는 문자에 대한 제한은 유지됩니다.

## 반환값

void - 아무것도 반환하지 않습니다. 성공도, 새 값도, 서버 확인도 반환되지 않습니다.

## 동작

- 먼저 현재 인터페이스 순서로 기존 창을 확인한 다음 새롭거나 업데이트된 서버 레이아웃을 확인합니다. 유형과 ID의 첫 번째 일치에서 한 번 실행됩니다. 특정 창의 경우 색인과 함께 NumGump*를 사용하세요.
- 보류 중인 모든 필드는 자동 버튼 응답 전에 적용됩니다. 하나의 스크립트에서 동일한 유형과 ID를 반복하면 아직 실행되지 않은 값을 대체합니다. 제한 — 1024 보류 중인 클라이언트 필드; 초과하면 스크립트 오류가 발생합니다.
- 절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 소유자를 취소하거나 그의 이름으로 Terminate을 입력하면 대기 시간이 제거됩니다. TerminateAll는 절차 완료 후 남은 내용을 포함하여 모든 내용을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.
- 필드로 제한된 텍스트는 단축되거나 거부될 수 있습니다. 발견된 요소는 여전히 일회성 작업을 사용합니다. 이 명령은 버튼 응답을 보내지 않으며 서버를 기다리지 않습니다. 확인하려면 GetGumpInfo/NumGumpTextEntry를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 즉시 채우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 매개변수 33는 원하는 요소의 예시 ID입니다. InfoGump의 실제 ID로 바꾸세요. 두 번째는 설정할 값입니다. 요소가 없으면 작업은 보류 상태로 유지됩니다.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

### 2. 열기 전 채우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 33는 요소의 ID이고, 100는 확인 ButtonID의 예이며, 0x40001234는 양식을 여는 개체의 serial입니다. 세 가지 값을 모두 자신의 값으로 바꾸십시오. 창이 나중에 도착한 경우에도 답변 전에 필드가 채워집니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. 보류 중인 값 바꾸기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 호출 모두 ID 33를 사용합니다. 요소가 아직 나타나지 않은 경우 마지막 값이 적용됩니다. 창이 이미 열려 있으면 두 변경 사항이 모두 순서대로 즉시 수행됩니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```
