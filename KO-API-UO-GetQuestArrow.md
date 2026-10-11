[Українська](API-UO-GetQuestArrow) · [Русский](RU-API-UO-GetQuestArrow) · [English](EN-API-UO-GetQuestArrow) · [Deutsch](DE-API-UO-GetQuestArrow) · [Français](FR-API-UO-GetQuestArrow) · [Italiano](IT-API-UO-GetQuestArrow) · [Español](ES-API-UO-GetQuestArrow) · [繁體中文](ZH-TW-API-UO-GetQuestArrow) · [日本語](JA-API-UO-GetQuestArrow) · [한국어](KO-API-UO-GetQuestArrow)

# UO.GetQuestArrow

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? arg0);
```

서버 작업 화살표의 위치를 ​​읽습니다. 서버에서 수신한 화살표가 가리키는 위치를 스크립트가 알 수 있도록 합니다. Track 명령을 읽지 않습니다.

## 매개변수

- `point` - 더 이상 사용되지 않는 선택적 자리 표시자입니다. UO.GetQuestArrow(point) 형식은 호환성을 위해 유지됩니다. 인수는 읽혀지거나 수정되지 않습니다. UO.GetQuestArrow() 및 해당 반환 배열을 사용하세요.

## 반환값

배열 [존재함, x, y], 정확히 3개의 정수. [0] - 1 (true), 서버 화살표가 있는 경우, 그렇지 않은 경우 0 (false); [1] - X, [2] - Y. 화살표 없음 [0, 0, 0]. [0] 필드만 부울 속성입니다. 전체 배열이 bool가 아닙니다. 화살표가 여러 개인 경우 먼저 저장된 화살표를 읽으며 ID 선택은 없습니다.

## 동작

- 서버 및 로컬 화살표는 별도로 저장됩니다. Track(0)은 서버 화살표를 제거하지 않습니다. 그래픽이 없으면 마커가 저장되고 창이 열릴 때 나타납니다. 게임 창을 닫아도 마커는 제거되지 않습니다. 연결을 끊으면 연결이 지워집니다. 서버는 화살표를 이동하거나 제거할 수 있습니다. 좌표는 목표가 달성 가능하다는 것을 증명하지 않습니다.
- 창 픽셀이 아닌 현재 지도의 셀 좌표입니다. Z 및 카드번호는 허용되지 않습니다. 지도에서 기존 지점을 선택합니다. 팀은 지형을 확인하거나 경로를 계획하거나 움직이는 표적을 따르지 않습니다.
- 더 이상 사용되지 않는 선택적 자리 표시자입니다. UO.GetQuestArrow(point) 형식은 호환성을 위해 유지됩니다. 인수는 읽혀지거나 수정되지 않습니다. UO.GetQuestArrow() 및 해당 반환 배열을 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 신청 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저 [0]를 선택합니다. 그러면 [1]/[2]는 X/Y로 읽을 수 있습니다. 전체 배열을 serial 또는 bool로 전달하지 마세요.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 게임 조건 - 시나리오 기능

**매개변수와 실행 흐름:**

- 서버 화살표의 좌표를 로컬 마커 Track에 복사합니다. 이것은 운동이 아닙니다. 나중에 서버가 화살표를 이동하면 로컬 화살표는 같은 지점에 유지됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ArrowDistance는 서버 지점까지의 거리 UO.GetDistance(x,y)를 반환하고, 화살표가 없으면 −1를 반환합니다. 최대 2개의 셀 거리에서는 로컬 Track만 제거되고 서버 화살표는 남습니다.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
