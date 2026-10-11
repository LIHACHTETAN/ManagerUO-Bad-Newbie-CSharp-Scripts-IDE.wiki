[Українська](API-UO-PMove) · [Русский](RU-API-UO-PMove) · [English](EN-API-UO-PMove) · [Deutsch](DE-API-UO-PMove) · [Français](FR-API-UO-PMove) · [Italiano](IT-API-UO-PMove) · [Español](ES-API-UO-PMove) · [繁體中文](ZH-TW-API-UO-PMove) · [日本語](JA-API-UO-PMove) · [한국어](KO-API-UO-PMove)

# UO.PMove

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.PMove(object? arg0, object? arg1);
void UO.PMove(object? arg0, object? arg1, object? arg2);
```

30초 제한으로 별도의 주요 단계를 통해 X/Y로 이동 명령이 호환됩니다.

## 매개변수

- `targetX` — 대상 세계 X.
- `x` — 대상 세계 X.
- `targetY` — 대상 세계 Y.
- `y` — 대상 세계 Y.
- `z` — 세 번째 호환 인수가 허용되지만 무시됩니다. 높이를 조절하려면 MoveXYZ를 사용하세요.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

## 동작

- 이는 우회에 대한 전체 검색 없이 시도 사이에 75ms의 일시 중지를 통해 대상을 향한 간단한 이동입니다. 장애물이 있는 새로운 시나리오의 경우 NewMoveXY를 사용하세요.
- 30초 내에 정확한 X/Y에 도달하지 못하면 메시지가 표시됩니다. 결과 void에서는 성공할 수 없습니다. 좌표를 비교해보세요.
- MoveOff는 이 명령의 주요 단계를 비활성화하고, MoveOn는 다시 활성화합니다. PMove 동작이 꺼진 상태에서도 여전히 한계까지 기다릴 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 다음 셀 전달 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y는 목적지를 지정합니다. MoveOn는 주요 단계를 활성화합니다.
- PMove는 숫자를 반환하지 않습니다. 위치를 별도로 읽습니다.

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

### 2. 좌표별 결과 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1445/1690를 접근 가능한 지점으로 바꾸세요.
- 검사는 두 좌표를 모두 비교합니다. UO.PMove(...)인 경우에는 장치가 적합하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1445;
    var y = 1690;
    UO.PMove(x, y);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Exact XY reached");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 세 번째 인수와 호환되는 형식은 스크립트 클래스입니다.

**매개변수와 실행 흐름:**

- X/Y는 현재와 동일하므로 갈 필요가 없습니다.
- z=20는 무시되어 최상층으로 올라가지 않습니다. 이를 위해서는 실제 계단 지점이 있는 MoveXYZ가 필요합니다.

## 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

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
        UO.PMove(UO.GetX(), UO.GetY(), 20);
        UO.Print("Actual Z=" + Convert.ToString(UO.GetZ()));
        return null;
    }
}
```
