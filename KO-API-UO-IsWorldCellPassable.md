[Українська](API-UO-IsWorldCellPassable) · [Русский](RU-API-UO-IsWorldCellPassable) · [English](EN-API-UO-IsWorldCellPassable) · [Deutsch](DE-API-UO-IsWorldCellPassable) · [Français](FR-API-UO-IsWorldCellPassable) · [Italiano](IT-API-UO-IsWorldCellPassable) · [Español](ES-API-UO-IsWorldCellPassable) · [繁體中文](ZH-TW-API-UO-IsWorldCellPassable) · [日本語](JA-API-UO-IsWorldCellPassable) · [한국어](KO-API-UO-IsWorldCellPassable)

# UO.IsWorldCellPassable

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

인접한 월드 셀로의 전환 하나를 확인하고 높이와 함께 통과 가능한 플래그를 반환합니다.

## 매개변수

- `CurrX` — 소스 셀의 필수 세계 X 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `CurrY` — 소스 셀의 필수 세계 Y 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `CurrZ` — 필수 초기 높이 −128..127. 이것은 층수가 아닌 세계의 높이입니다. 잘못된 높이는 거부되고 잘리지 않습니다.
- `DestX` — 대상 셀의 필수 세계 X 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `DestY` — 대상 셀의 필수 세계 Y 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `DestZ` - 필수 입력 예비 Z, 일반적으로 CurrZ. 이는 var가 아닙니다. 변수가 변경되지 않고 필요한 층을 설정하지 않습니다. 결과[1]에서 계산된 높이를 읽어옵니다. 이 다리는 항상 높이를 반환합니다. Pascal 형식과의 호환성을 위해서는 인수가 필요합니다.
- `WorldNum` — 필수 카드 번호: UO.WorldNum(). 알려진 치수가 있는 현재 지도만 확인됩니다. 다른 지도는 로드되지 않습니다.

## 반환값

2개의 배열 int: [0] - 통과 가능성, 1(조건 충족), 0(조건 충족 안 됨); [1] - Z을 계산했습니다. 첫 번째 요소만 논리적입니다. 배열 자체는 true와 비교할 수 없습니다. 높이 0/음수는 허용됩니다. [0]=0의 경우 높이는 도달 가능성을 증명하지 않습니다. 인수를 거부하면 [0, CurrZ]가 반환됩니다.

## 동작

- 움직임, 문 열림, 십자선 또는 네트워크 패킷이 없습니다. 기존 로컬 지오메트리를 읽습니다. 서버는 나중에 단계를 거부할 수 있습니다. 두 요청이 서로 다른 상태를 볼 수 있습니다.
- 인접한 셀이 허용됩니다(X/Y 차이는 1 이하). 더 먼 대상, 지도 너머, 캐릭터/카드 부재 및 IsDestroyed 계산 전 거부를 제공합니다. 전체 경로를 확인하려면 GetPathArray 또는 NewMoveXY를 사용하세요.
- 동일 유효 X/Y는 충돌 검사 없이 [1, CurrZ]를 제공합니다. 단계가 필요하지 않습니다. 이것은 새장에서 탈출하는 능력을 테스트하는 것이 아닙니다. 캐릭터의 상태와 현재 패스파인더 규칙은 인접한 단계에 영향을 미칩니다. 로드된 형상이 없으면 거부될 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 동쪽 셀 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y/z는 시작 위치, x+1/y는 인접 셀, 여섯 번째 매개변수 z는 예비 Z, 마지막 매개변수는 현재 카드입니다. 결과[1]를 사용하기 전에 결과[0]를 확인합니다.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 입력 인수를 변경하지 않고 Z 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 호출 후에도 proposedZ는 0로 유지됩니다. targetZ은 인수가 아닌 결과[1]에서 가져옵니다. 실패 시 예제에서는 높이에 대해 추론하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 기능 IsCellOpen - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main 아래의 전체 도우미는 소스 X/Y/Z, 대상 X/Y 및 맵을 허용합니다. 필요한 여섯 번째 인수를 추가하고 배열이 아닌 int 1/0만 반환합니다. 따라서 IsCellOpen의 결과는 true와 비교할 수 있습니다. 코드는 문자를 이동하지 않습니다.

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
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
