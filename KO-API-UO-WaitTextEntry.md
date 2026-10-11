[Українська](API-UO-WaitTextEntry) · [Русский](RU-API-UO-WaitTextEntry) · [English](EN-API-UO-WaitTextEntry) · [Deutsch](DE-API-UO-WaitTextEntry) · [Français](FR-API-UO-WaitTextEntry) · [Italiano](IT-API-UO-WaitTextEntry) · [Español](ES-API-UO-WaitTextEntry) · [繁體中文](ZH-TW-API-UO-WaitTextEntry) · [日本語](JA-API-UO-WaitTextEntry) · [한국어](KO-API-UO-WaitTextEntry)

# UO.WaitTextEntry

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.WaitTextEntry(object? arg0);
```

현재 검프의 텍스트 항목에 텍스트를 쓰려고 합니다.

## 매개변수

- `Value` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1는 일반적인 null 인덱스가 아닙니다. 검프 구현에서 기존 필드가 ID에 매핑되는 경우에만 쓰기가 가능합니다.
- 향후 검프를 기다리지 않고 프롬프트를 열지 않으며 후크를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue 메시지가 표시됩니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 검프의 텍스트 항목에 텍스트를 쓰려고 합니다.

```csharp
UO.WaitTextEntry("Example");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1는 일반적인 null 인덱스가 아닙니다. 검프 구현에서 기존 필드가 ID에 매핑되는 경우에만 쓰기가 가능합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 향후 검프를 기다리지 않고 프롬프트를 열지 않으며 후크를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue 메시지가 표시됩니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```
