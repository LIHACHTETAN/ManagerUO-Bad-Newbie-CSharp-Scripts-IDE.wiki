[Українська](API-UO-WaitGumpEntry) · [Русский](RU-API-UO-WaitGumpEntry) · [English](EN-API-UO-WaitGumpEntry) · [Deutsch](DE-API-UO-WaitGumpEntry) · [Français](FR-API-UO-WaitGumpEntry) · [Italiano](IT-API-UO-WaitGumpEntry) · [Español](ES-API-UO-WaitGumpEntry) · [繁體中文](ZH-TW-API-UO-WaitGumpEntry) · [日本語](JA-API-UO-WaitGumpEntry) · [한국어](KO-API-UO-WaitGumpEntry)

# UO.WaitGumpEntry

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.WaitGumpEntry(object? arg0, object? arg1);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

현재 검프의 텍스트 입력 필드를 최대 3개까지 변경합니다.

## 매개변수

- `index` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index2` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index3` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `state` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `text` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `state2` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `text2` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `state3` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `text3` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.
- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 검프의 텍스트 입력 필드를 최대 3개까지 변경합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
