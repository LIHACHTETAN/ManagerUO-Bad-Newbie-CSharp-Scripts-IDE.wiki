[Українська](API-UO-GetDistance) · [Русский](RU-API-UO-GetDistance) · [English](EN-API-UO-GetDistance) · [Deutsch](DE-API-UO-GetDistance) · [Français](FR-API-UO-GetDistance) · [Italiano](IT-API-UO-GetDistance) · [Español](ES-API-UO-GetDistance) · [繁體中文](ZH-TW-API-UO-GetDistance) · [日本語](JA-API-UO-GetDistance) · [한국어](KO-API-UO-GetDistance)

# UO.GetDistance

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

최대 X/Y 차이를 기준으로 셀 내 거리를 측정합니다. 이는 길찾기가 없는 기하학적 추정입니다.

## 매개변수

- `id` — 하나의 인수: serial 또는 로드된 객체의 별칭, 얻고자 하는 거리.
- `ObjID` — 하나의 인수: serial 또는 로드된 객체의 별칭, 얻고자 하는 거리.
- `x` — 두 가지 인수: 세계 목적지. 시작은 GetX(self), GetY(self)입니다.
- `y` — 두 가지 인수: 세계 목적지. 시작은 GetX(self), GetY(self)입니다.
- `id1` - 3개의 인수 형식 - serial/좌표가 원점 역할을 하는 객체의 별칭입니다.
- `x1` — 4개의 인수 형식으로 원점의 좌표입니다. 이 양식에는 개체가 필요하지 않습니다.
- `y1` — 4개의 인수 형식으로 원점의 좌표입니다. 이 양식에는 개체가 필요하지 않습니다.
- `x2` — 3/4개의 인수가 있는 양식에서 끝 좌표입니다. 두 번째 개체의 serial와 혼동하지 마세요.
- `y2` — 3/4개의 인수가 있는 양식에서 끝 좌표입니다. 두 번째 개체의 serial와 혼동하지 마세요.

## 반환값

int - max(abs(x2-x1), abs(y2-y1)): 인접한 셀에 대한 수평, 수직 및 대각선 거리가 1입니다. 높이 Z 및 장애물은 고려되지 않습니다. 알 수 없는 serial의 경우 단일 인수 형식은 0를 반환합니다. 문자가 없는 기존 개체의 경우 - 65535. 알 수 없는 id1의 경우 3인수 형식은 (0,0)를 사용하므로 먼저 Exists(id1)을 확인하세요.

## 동작

- 단일 객체 형태는 현재 World.RangeSize 범위 중심과 움직이는 몹의 단계 대기열의 마지막 위치를 사용합니다. 이동 중에는 GetX/GetY를 통한 계산 결과와 다를 수 있습니다.
- 좌표 양식은 전달된 숫자와 함께 작동합니다. 게임 좌표의 경우 0..65535 범위를 사용합니다. 극단적인 int 값과 차이 오버플로는 좌표를 지원하지 않습니다.
- 팀은 목표가 달성될 것이라고 약속하지 않습니다. 이동하려면 MoveXY/NewMoveXY가 필요하고 결과를 확인해야 합니다. 벽은 실제 경로를 더 길게 만들 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 대상 범위 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 대상은 type이 아니라 serial입니다. Exists 검사는 알 수 없는 물체의 영점이 가까운 대상으로 오인되는 것을 방지합니다.
- distance<=2는 X/Y 범위를 확인합니다. 가시성과 통행성은 별도로 확인됩니다.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 두 점 사이의 거리 - 스크립트 기능

**매개변수와 실행 흐름:**

- x1=100, y1=200, x2=103, y2=204. 차이점은 3와 4입니다.
- 결과는 7도 아니고 유클리드 5도 아닌 4입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

### 3. 개체와 캐릭터에서 시작 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 개의 x/y 인수는 현재 위치 self를 사용합니다. 세 개의 인수 id1/x2/y2를 사용하면 시작 개체를 명시적으로 지정할 수 있습니다.
- 일정한 위치에서 두 양은 모두 3와 같습니다. 좌표는 지도 경계 내에 있어야 합니다.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```
