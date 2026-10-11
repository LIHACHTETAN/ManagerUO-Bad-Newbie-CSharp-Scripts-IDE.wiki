[Українська](API-UO-RDblClick) · [Русский](RU-API-UO-RDblClick) · [English](EN-API-UO-RDblClick) · [Deutsch](DE-API-UO-RDblClick) · [Français](FR-API-UO-RDblClick) · [Italiano](IT-API-UO-RDblClick) · [Español](ES-API-UO-RDblClick) · [繁體中文](ZH-TW-API-UO-RDblClick) · [日本語](JA-API-UO-RDblClick) · [한국어](KO-API-UO-RDblClick)

# UO.RDblClick

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.RDblClick(object? arg0, object? arg1);
```

더블 마우스 클릭을 합성합니다: 오른쪽 버튼.

## 매개변수

- `x` - int X 창 픽셀 ClassicUO, 세계 좌표 아님.
- `y` - int Y 창 픽셀 ClassicUO, 세계 좌표 아님.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 브리지는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton 아래/위를 두 번 업데이트합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.
- 입력 포커스가 있는 열린 ClassicUO 그래픽 창이 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException을 던집니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 더블 마우스 클릭을 합성합니다: 오른쪽 버튼.

```csharp
UO.RDblClick(100, 100);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 브리지는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton 아래/위를 두 번 업데이트합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 입력 포커스가 있는 열린 ClassicUO 그래픽 창이 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException을 던집니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```
