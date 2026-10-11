[Українська](API-UO-ClearInfoWindow) · [Русский](RU-API-UO-ClearInfoWindow) · [English](EN-API-UO-ClearInfoWindow) · [Deutsch](DE-API-UO-ClearInfoWindow) · [Français](FR-API-UO-ClearInfoWindow) · [Italiano](IT-API-UO-ClearInfoWindow) · [Español](ES-API-UO-ClearInfoWindow) · [繁體中文](ZH-TW-API-UO-ClearInfoWindow) · [日本語](JA-API-UO-ClearInfoWindow) · [한국어](KO-API-UO-ClearInfoWindow)

# UO.ClearInfoWindow

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClearInfoWindow();
```

클라이언트 텍스트 창의 줄을 지웁니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- TextClear 버퍼를 지웁니다. 창이 열려 있으면 빈 내용으로 업데이트합니다. 창이 반드시 닫히는 것은 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 상태 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 텍스트 창의 줄을 지웁니다.

```csharp
UO.ClearInfoWindow();
```

### 2. 설정 후 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전에 추가한 텍스트 창 줄을 지웁니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

### 3. 재제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```
