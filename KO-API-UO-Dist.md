[Українська](API-UO-Dist) · [Русский](RU-API-UO-Dist) · [English](EN-API-UO-Dist) · [Deutsch](DE-API-UO-Dist) · [Français](FR-API-UO-Dist) · [Italiano](IT-API-UO-Dist) · [Español](ES-API-UO-Dist) · [繁體中文](ZH-TW-API-UO-Dist) · [日本語](JA-API-UO-Dist) · [한국어](KO-API-UO-Dist)

# UO.Dist

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

두 월드 포인트 사이의 셀 거리(절대 차이 X 및 Y 중 가장 큰 값)를 계산합니다.

## 매개변수

- `Xfrom` — 시작점의 X 좌표입니다.
- `Yfrom` — 시작점의 Y 좌표입니다.
- `Xto` — X 할당 좌표입니다.
- `Yto` — Y 할당 좌표입니다.

## 반환값

int — 셀 내 거리, 유효한 좌표의 경우 음수가 아닙니다. 0는 동일한 XY, 1 - 하나의 셀을 의미합니다. 이는 성공의 신호가 아니라 수량입니다. 별도의 비교 거리 <= 2는 bool true 또는 false를 반환합니다. 거리 자체는 int로 유지됩니다.

## 동작

- 좌표만 계산합니다. 배치 없음, 대기 없음, 지도 로드 없음, 장애물 확인 없음, Z 없음, 세계 지도 없음. 팀은 통과 가능한 경로를 찾지 않으며 목표 달성을 보장하지 않습니다. 점은 동일한 좌표계에 속해야 합니다. 장애물을 피하면 경로가 길어질 수 있습니다.
- 네 가지 매개변수가 모두 필요합니다. 문서화된 범위 0..65535의 세계 좌표 int를 보냅니다. object? 서명에 있는 항목의 ID가 아닌 범용 어댑터를 나타냅니다. 이 명령에는 기본값이 없으며 가슴 내부의 좌표, 다섯 번째 Z 및 하나의 개체로 과부하가 발생합니다.
- 공식: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). 점을 다시 정렬해도 결과는 동일합니다. 이것은 유클리드 거리도 아니고, 차이의 합도 아니고, 장애물을 돌 때의 걸음 수도 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- (100,100)에서 (103,104)까지: 절대 차이는 3 및 4이며 최대 4입니다. 주요 수익은 int 4입니다.
- int — 셀 내 거리, 유효한 좌표의 경우 음수가 아닙니다. 0는 동일한 XY, 1 - 하나의 셀을 의미합니다. 이는 성공의 신호가 아니라 수량입니다. 별도의 비교 거리 <= 2는 bool true 또는 false를 반환합니다. 거리 자체는 int로 유지됩니다.
- 공식: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). 점을 다시 정렬해도 결과는 동일합니다. 이것은 유클리드 거리도 아니고, 차이의 합도 아니고, 장애물을 돌 때의 걸음 수도 아닙니다.

```csharp
return UO.Dist(100,100,103,104);
```

### 2. 결과를 올바르게 확인하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- (100,100)에서 (101,99)까지의 거리는 1입니다. 거리<=2를 별도로 비교하면 true=1가 됩니다. Main은 "1:1"를 반환합니다. 첫 번째 단위는 거리이고 두 번째 단위는 비교의 논리적 결과입니다.
- int — 셀 내 거리, 유효한 좌표의 경우 음수가 아닙니다. 0는 동일한 XY, 1 - 하나의 셀을 의미합니다. 이는 성공의 신호가 아니라 수량입니다. 별도의 비교 거리 <= 2는 bool true 또는 false를 반환합니다. 거리 자체는 int로 유지됩니다.
- 공식: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). 점을 다시 정렬해도 결과는 동일합니다. 이것은 유클리드 거리도 아니고, 차이의 합도 아니고, 장애물을 돌 때의 걸음 수도 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

### 3. 전체 스크립트 구문 분석 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Dist는 4를 반환합니다. RebuildTileDistance는 Abs를 통해 차이를 계산하고 비교한 후 더 큰 값을 반환하며 4도 마찬가지입니다. 메인은 "4:4"를 반환합니다. 보조자는 예제에 완전히 표시되며 다른 엔진 명령이 아닙니다.
- int — 셀 내 거리, 유효한 좌표의 경우 음수가 아닙니다. 0는 동일한 XY, 1 - 하나의 셀을 의미합니다. 이는 성공의 신호가 아니라 수량입니다. 별도의 비교 거리 <= 2는 bool true 또는 false를 반환합니다. 거리 자체는 int로 유지됩니다.
- 공식: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). 점을 다시 정렬해도 결과는 동일합니다. 이것은 유클리드 거리도 아니고, 차이의 합도 아니고, 장애물을 돌 때의 걸음 수도 아닙니다.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
