[Українська](API-UO-SelectGump) · [Русский](RU-API-UO-SelectGump) · [English](EN-API-UO-SelectGump) · [Deutsch](DE-API-UO-SelectGump) · [Français](FR-API-UO-SelectGump) · [Italiano](IT-API-UO-SelectGump) · [Español](ES-API-UO-SelectGump) · [繁體中文](ZH-TW-API-UO-SelectGump) · [日本語](JA-API-UO-SelectGump) · [한국어](KO-API-UO-SelectGump)

# UO.SelectGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SelectGump(object? arg0);
```

후속 호출을 위해 기존 서버 Gump를 선택합니다.

## 매개변수

- `id` - int: LocalSerial 또는 ServerSerial를 먼저 일치시킨 다음 현재 검프 목록에서 인덱스 0을 찾습니다. ID 버튼이 아닙니다.
- `gumpId` - int: LocalSerial 또는 ServerSerial를 먼저 일치시킨 다음 현재 검프 목록에서 인덱스 0을 찾습니다. ID 버튼이 아닙니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial이 일치하지 않으면 0..count-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 검프가 null가 되고 메시지가 표시됩니다.
- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. 안정적인 선택을 위해 현재 serial/id를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 후속 호출을 위해 기존 서버 Gump를 선택합니다.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial이 일치하지 않으면 0..count-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 검프가 null가 되고 메시지가 표시됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. 안정적인 선택을 위해 현재 serial/id를 사용하세요.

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
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
