[Українська](API-UO-TargetID) · [Русский](RU-API-UO-TargetID) · [English](EN-API-UO-TargetID) · [Deutsch](DE-API-UO-TargetID) · [Français](FR-API-UO-TargetID) · [Italiano](IT-API-UO-TargetID) · [Español](ES-API-UO-TargetID) · [繁體中文](ZH-TW-API-UO-TargetID) · [日本語](JA-API-UO-TargetID) · [한국어](KO-API-UO-TargetID)

# UO.TargetID

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.TargetID();
```

현재 대상 커서의 ID를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int - 마지막 개체의 serial가 아닌 커서의 32 비트 ID. 커서가 없으면 0가 반환됩니다. 최상위 비트가 설정된 경우 int는 음수입니다. Int2Hex는 비트를 저장합니다. 실제 cursorID=0 및 로컬 범위에서는 0도 제공할 수 있습니다. TargetPresent에서 활동을 확인하세요. 이 클라이언트에서는 null ID에 대한 null이 아닌 특수 대체가 사용되지 않습니다.

## 동작

- LastTarget/GetSerial("lasttarget")는 선택한 개체를 참조하고, TargetID는 대상 요청을 참조합니다. 이 값은 서로 대체될 수 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 활성 커서의 ID 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다.
- Int2Hex을 사용하면 최상위 비트를 포함하여 ID의 모든 비트를 볼 수 있습니다.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 두 가지 유형을 구별 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 커서 — 시야의 ID, 물체의 object — serial.
- TargetToObject에서는 커서가 아닌 object가 전달됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

### 3. 대기 후 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 1000 — 대기 시간 초과(밀리초).
- 발생 징후는 결과 WaitForTarget입니다. 이를 위해 커서 기호가 확인되지 않습니다.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
