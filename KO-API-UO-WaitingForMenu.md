[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

필요한 서버 메뉴 표시 횟수는 제한되어 있습니다.

## 매개변수

- `delay` — int 시간 초과(밀리초), 음수는 0가 됩니다. 0를 사용해도 한 번의 검사가 수행됩니다.
- `delayValue` — int 시간 초과(밀리초), 음수는 0가 됩니다. 0를 사용해도 한 번의 검사가 수행됩니다.
- `menuCount` — 선택적인 등장 횟수, 최소 1; 기본값은 1입니다. 이것은 메뉴 항목의 개수가 아닙니다.
- `menuCountValue` — 선택적인 등장 횟수, 최소 1; 기본값은 1입니다. 이것은 메뉴 항목의 개수가 아닙니다.
- `blockMenu` — 0이 아닌 선택적 숫자는 조건이 충족되면 메뉴를 닫습니다. 0가 그를 떠난다.
- `blockMenuValue` — 0이 아닌 선택적 숫자는 조건이 충족되면 메뉴를 닫습니다. 0가 그를 떠난다.
- `menuName` - 정확한 제목(선택 사항), 대소문자 구분; 비어 있으면 누구나 허용됩니다.
- `menuNameValue` - 정확한 제목(선택 사항), 대소문자 구분; 비어 있으면 누구나 허용됩니다.
- `skillOrSerial` - 선택적 마지막 인수: TriggerWaitAction는 이름이 지정된 스킬이나 serial라는 개체를 먼저 사용할 수 있습니다. 기본적으로 0는 아무 작업도 수행하지 않습니다.

## 반환값

숫자 플래그 int: 1 - 적어도 menuCount 다른 항목이 발견되고 마지막 항목에 원하는 제목이 있습니다. 0 - 시간 초과. 기존 메뉴는 바로 카운트가 가능합니다.

## 동작

- TriggerWaitAction가 GetLastMenuIdentity을 읽은 후; 새로운 신원은 카운터를 증가시킵니다. 빈 ID는 이전 ID의 메모리를 재설정하므로 닫거나 다시 연 후에 동일한 메뉴를 다시 계산할 수 있습니다.
- 개수 경계는 새 ID로만 확인됩니다. 와 일치하면 blockMenu 메뉴를 닫습니다. 확인 사이 UO.Wait ~ 25 ms; 헤더는 하위 문자열이 아닌 서수로 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 필요한 서버 메뉴 표시 횟수는 제한되어 있습니다.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TriggerWaitAction가 GetLastMenuIdentity을 읽은 후; 새로운 신원은 카운터를 증가시킵니다. 빈 ID는 이전 ID의 메모리를 재설정하므로 닫거나 다시 연 후에 동일한 메뉴를 다시 계산할 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 개수 경계는 새 ID로만 확인됩니다. 와 일치하면 blockMenu 메뉴를 닫습니다. 확인 사이 UO.Wait ~ 25 ms; 헤더는 하위 문자열이 아닌 서수로 확인됩니다.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
