[Українська](API-UO-GetSurfaceZ) · [Русский](RU-API-UO-GetSurfaceZ) · [English](EN-API-UO-GetSurfaceZ) · [Deutsch](DE-API-UO-GetSurfaceZ) · [Français](FR-API-UO-GetSurfaceZ) · [Italiano](IT-API-UO-GetSurfaceZ) · [Español](ES-API-UO-GetSurfaceZ) · [繁體中文](ZH-TW-API-UO-GetSurfaceZ) · [日本語](JA-API-UO-GetSurfaceZ) · [한국어](KO-API-UO-GetSurfaceZ)

# UO.GetSurfaceZ

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetSurfaceZ(object? arg0, object? arg1, object? arg2);
```

셀 내 지표면의 평균 높이를 읽습니다.

## 매개변수

- `X` — 검프의 위치가 아닌 현재 지도 셀의 세계 좌표 X입니다.
- `Y` — 현재 지도 셀의 월드 Y 좌표입니다.
- `WorldNum` — 카드/패싯 번호; UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.

## 반환값

int - Land.AverageZ(음수 높이 및 0 포함). 지도/지면이 없거나 지도 불일치가 있는 경우 0가 반환되므로 이 값은 누락된 데이터와 실제 높이 0를 구별하지 않습니다. bool, 바닥이나 가장 가까운 정적의 높이가 아닙니다.

## 동작

- 이 명령은 로컬 지도를 읽고 이동이나 대상을 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터 아래 평균 높이 - 직접 스크립트

**매개변수와 실행 흐름:**

- 세 매개변수는 모두 지도의 현재 셀과 관련됩니다. z는 이동의 결과가 아닌 숫자 높이입니다.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

### 2. 읽기 전에 지상 가용성 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- GetMapCell는 누락된 데이터를 높이 0와 구별하는 데 필요합니다. 지도는 두 번의 호출 사이에 계속 변경될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 동쪽 평균 높이의 변화 표시 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 차이는 지구의 경사를 나타냅니다. 이 예에서는 아무것도 이동하지 않으며 경로를 계산하지도 않습니다.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
