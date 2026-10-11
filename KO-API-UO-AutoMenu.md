[Українська](API-UO-AutoMenu) · [Русский](RU-API-UO-AutoMenu) · [English](EN-API-UO-AutoMenu) · [Deutsch](DE-API-UO-AutoMenu) · [Français](FR-API-UO-AutoMenu) · [Italiano](IT-API-UO-AutoMenu) · [Español](ES-API-UO-AutoMenu) · [繁體中文](ZH-TW-API-UO-AutoMenu) · [日本語](JA-API-UO-AutoMenu) · [한국어](KO-API-UO-AutoMenu)

# UO.AutoMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

영구 메뉴 후크 등록: 적절한 캡션이 있는 서버 메뉴가 나타나면 클라이언트는 적절한 항목을 선택합니다. 호출은 메뉴를 열지 않으며 동기적으로 기다리지 않습니다.

## 매개변수

- `prompt` — 서버 메뉴 제목의 하위 문자열입니다.
- `choice` — 메뉴 항목 서명의 하위 문자열입니다.

## 반환값

`void`. 호출은 후크를 등록할 뿐이며 메뉴를 찾았는지 또는 항목이 성공적으로 선택되었는지 여부는 보고하지 않습니다.

## 동작

- 클라이언트가 업데이트될 때마다 후크는 아직 닫히지 않았으며 제목에 `prompt`이 포함된 서버 메뉴를 찾습니다. 서명에 `choice`이 포함된 항목이 발견되면 클라이언트는 해당 항목을 선택합니다. 후크는 선택 후에도 등록된 상태로 유지되므로 후속 일치 메뉴에서 작동합니다. `UO.CancelMenu()`를 사용하여 후크를 제거할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. "재료 선택"이라는 제목의 메뉴가 나타날 때까지 기다렸다가 "구리"라는 텍스트가 있는 항목을 선택합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- "재료 선택"이라는 제목의 메뉴가 나타날 때까지 기다렸다가 "구리"라는 텍스트가 있는 항목을 선택합니다.

```csharp
UO.AutoMenu("Choose material", "Copper");
```

### 2. 하위 문자열은 대소문자를 구분하지 않고 비교됩니다. 후크는 후속 일치 메뉴에도 영향을 미칩니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 하위 문자열은 대소문자를 구분하지 않고 비교됩니다. 후크는 후속 일치 메뉴에도 영향을 미칩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

### 3. 이 작업 기간 동안 후크를 등록한 다음 이 클라이언트에 대한 모든 후크를 삭제합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 작업 기간 동안 후크를 등록한 다음 이 클라이언트에 대한 모든 후크를 삭제합니다.
- 메뉴가 나타나기 전에 다른 스크립트 작업을 수행할 수 있습니다.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```
