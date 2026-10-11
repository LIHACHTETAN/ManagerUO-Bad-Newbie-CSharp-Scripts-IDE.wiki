[Українська](API-UO-PrivateGetTile) · [Русский](RU-API-UO-PrivateGetTile) · [English](EN-API-UO-PrivateGetTile) · [Deutsch](DE-API-UO-PrivateGetTile) · [Français](FR-API-UO-PrivateGetTile) · [Italiano](IT-API-UO-PrivateGetTile) · [Español](ES-API-UO-PrivateGetTile) · [繁體中文](ZH-TW-API-UO-PrivateGetTile) · [日本語](JA-API-UO-PrivateGetTile) · [한국어](KO-API-UO-PrivateGetTile)

# UO.PrivateGetTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

로컬 셀에서 주어진 범위의 첫 번째 graphic를 검색합니다.

## 매개변수

- `x` — int 현재 지도의 세계 좌표입니다.
- `y` — int 현재 지도의 세계 좌표입니다.
- `unknown` — 레거시 매개변수 int는 구문에 보존되지만 브리지에서는 이를 사용하지 않습니다.
- `minTile` - int 포함 경계 graphic. 순서는 자동으로 변경되지 않습니다. minTile>maxTile가 일치하지 않습니다.
- `maxTile` - int 포함 경계 graphic. 순서는 자동으로 변경되지 않습니다. minTile>maxTile가 일치하지 않습니다.

## 반환값

string 첫 번째 일치 graphic의 "0xXXXX"; "0x0000" - 일치 항목이 없거나 지도가 로드되지 않았습니다. 실제 graphic=0에도 이 표현이 있습니다.

## 동작

- PrivateGetTile는 맵 순서에 따라 모든 셀 객체의 TNext 체인을 순회하고 graphic>=minTile && graphic<=maxTile를 비교합니다. 정적만 필터링하지 않고 hue/높이를 고려하지 않습니다.
- 패스파인더/서버 요청이 없습니다. 정확한 구조화된 기하학을 위해서는 GetWorldCell/ReadStaticsXY를 사용하세요. 누락된 카드의 가드는 이전의 일치하지 않는 파수꾼을 반환합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 셀에서 주어진 범위의 첫 번째 graphic를 검색합니다.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- PrivateGetTile는 맵 순서에 따라 모든 셀 객체의 TNext 체인을 순회하고 graphic>=minTile && graphic<=maxTile를 비교합니다. 정적만 필터링하지 않고 hue/높이를 고려하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 패스파인더/서버 요청이 없습니다. 정확한 구조화된 기하학을 위해서는 GetWorldCell/ReadStaticsXY를 사용하세요. 누락된 카드의 가드는 이전의 일치하지 않는 파수꾼을 반환합니다.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
