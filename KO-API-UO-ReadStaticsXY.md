[Українська](API-UO-ReadStaticsXY) · [Русский](RU-API-UO-ReadStaticsXY) · [English](EN-API-UO-ReadStaticsXY) · [Deutsch](DE-API-UO-ReadStaticsXY) · [Français](FR-API-UO-ReadStaticsXY) · [Italiano](IT-API-UO-ReadStaticsXY) · [Español](ES-API-UO-ReadStaticsXY) · [繁體中文](ZH-TW-API-UO-ReadStaticsXY) · [日本語](JA-API-UO-ReadStaticsXY) · [한국어](KO-API-UO-ReadStaticsXY)

# UO.ReadStaticsXY

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.ReadStaticsXY(object? arg0, object? arg1, object? arg2);
```

셀에 있는 현재 카드의 플랫 정적 레코드를 읽습니다.

## 매개변수

- `X` — 셀의 int 세계 좌표입니다.
- `Y` — 셀의 int 세계 좌표입니다.
- `WorldNum` — int 현재 카드 번호. 다른 맵은 로드되지 않고 빈 배열을 제공합니다.

## 반환값

배열 int, 삼중 [graphic, Z, hue, graphic, Z, hue, ...]. 맵/불일치 없음 WorldNum은 빈 배열입니다.

## 동작

- Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item이 포함됩니다. 토지는 제외됩니다. 이는 파스칼 레코드나 중첩된 세 요소 레코드의 배열이 아닙니다.
- 레코드 수 = ArrayLength(결과)/3. 다운로드한 데이터만 읽습니다. 서버에 알 수 없는 형상에 대한 요청이 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 셀에 있는 현재 카드의 플랫 정적 레코드를 읽습니다.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item이 포함됩니다. 토지는 제외됩니다. 이는 파스칼 레코드나 중첩된 세 요소 레코드의 배열이 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 레코드 수 = ArrayLength(결과)/3. 다운로드한 데이터만 읽습니다. 서버에 알 수 없는 형상에 대한 요청이 없습니다.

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
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
