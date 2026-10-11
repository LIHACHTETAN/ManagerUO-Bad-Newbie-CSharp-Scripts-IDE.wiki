[Українська](API-UO-ClearContextMenu) · [Русский](RU-API-UO-ClearContextMenu) · [English](EN-API-UO-ClearContextMenu) · [Deutsch](DE-API-UO-ClearContextMenu) · [Français](FR-API-UO-ClearContextMenu) · [Italiano](IT-API-UO-ClearContextMenu) · [Español](ES-API-UO-ClearContextMenu) · [繁體中文](ZH-TW-API-UO-ClearContextMenu) · [日本語](JA-API-UO-ClearContextMenu) · [한국어](KO-API-UO-ClearContextMenu)

# UO.ClearContextMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClearContextMenu();
```

현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 모델이 있는 경우 ServerMenus.Context에서 Dispose를 호출합니다. 다음 요청 후에 새 서버 메뉴가 나타날 수 있습니다. 이것은 CloseMenu이 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 상태 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.

```csharp
UO.ClearContextMenu();
```

### 2. 설정 후 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 스냅샷을 읽은 후 로컬 컨텍스트 메뉴를 제거합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```
