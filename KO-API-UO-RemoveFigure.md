[Українська](API-UO-RemoveFigure) · [Русский](RU-API-UO-RemoveFigure) · [English](EN-API-UO-RemoveFigure) · [Deutsch](DE-API-UO-RemoveFigure) · [Français](FR-API-UO-RemoveFigure) · [Italiano](IT-API-UO-RemoveFigure) · [Español](ES-API-UO-RemoveFigure) · [繁體中文](ZH-TW-API-UO-RemoveFigure) · [日本語](JA-API-UO-RemoveFigure) · [한국어](KO-API-UO-RemoveFigure)

# UO.RemoveFigure

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.RemoveFigure(object? arg0);
```

ID로 지역 지도 그림을 삭제합니다.

## 매개변수

- `FigureID` - int ID, AddFigure를 반환했습니다. 이것은 serial 아이템도 아니고 ID 검프도 아닙니다.

## 반환값

int — 브리지의 결과.RemoveMapFigure: 1/0 제거된 그림의 존재 여부. 브릿지 결과에 관계없이 런타임 항목이 삭제됩니다.

## 동작

- 먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출하고 브리지 결과를 반환합니다. 알 수 없음 ID는 모양을 생성하지 않거나 서버 작업을 트리거하지 않습니다.
- 지도의 지역적 모습은 세계의 대상이 아니다. 다른 모양과 서버 형상은 변경되지 않습니다.
- WorldMapGump는 프로세스의 정적 사전에 그림을 저장합니다. 한 세계/프로필의 일반 스크립트/채팅/매크로는 공통 GetPersistentState 및 카운터 ID를 사용합니다. 개별 관리자 프로세스는 도면을 공유하지 않습니다. World.Clear/YokoScripts.Clear 및 프로필 로드 로드는 이 사전을 지우거나 복원하지 않습니다(로더는 UserStatics만 복원합니다). 따라서 도면은 worldNum를 고려하여 동일한 프로세스에서 월드/프로필 변경에도 살아남을 수 있습니다. 새로운 상태는 기존 ID 도면을 다시 강조할 수 있습니다. ClearFigures 도면과 현재 상태 기록을 명시적으로 지웁니다. 성공 - 표시 증명이 아닌 데이터 쓰기/삭제.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID로 지역 지도 그림을 삭제합니다.

```csharp
UO.Print(UO.RemoveFigure(1));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출하고 브리지 결과를 반환합니다. 알 수 없음 ID는 모양을 생성하지 않거나 서버 작업을 트리거하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지도의 지역적 모습은 세계의 대상이 아니다. 다른 모양과 서버 형상은 변경되지 않습니다.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```
