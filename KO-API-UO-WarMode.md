[Українська](API-UO-WarMode) · [Русский](RU-API-UO-WarMode) · [English](EN-API-UO-WarMode) · [Deutsch](DE-API-UO-WarMode) · [Français](FR-API-UO-WarMode) · [Italiano](IT-API-UO-WarMode) · [Español](ES-API-UO-WarMode) · [繁體中文](ZH-TW-API-UO-WarMode) · [日本語](JA-API-UO-WarMode) · [한국어](KO-API-UO-WarMode)

# UO.WarMode

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

캐릭터의 전투 모드를 읽거나 쿼리합니다.

## 매개변수

- `mode` — 선택적 int: 0는 비활성화되고 0이 아닌 값은 활성화됩니다. 인수가 없는 형식은 읽기만 합니다.

## 반환값

인수 없음 숫자 플래그 int: 1 - 현재 플레이어가 전투 모드에 있음, 0 - 평화 모드/플레이어 없음. 모드 - null에서는 결과가 없습니다.

## 동작

- WarMode()는 Player.InWarMode를 로컬에서 읽습니다. WarMode(모드)는 선택한 모드로 GameActions.ToggleWarMode를 호출합니다. 플레이어가 없으면 요청이 실행되지 않습니다.
- 인수가 있는 양식의 결과를 변수에 할당하지 마십시오. 즉시 다시 읽는 것은 온라인 확인이 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 전투 모드를 읽거나 쿼리합니다.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- WarMode()는 Player.InWarMode를 로컬에서 읽습니다. WarMode(모드)는 선택한 모드로 GameActions.ToggleWarMode를 호출합니다. 플레이어가 없으면 요청이 실행되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 있는 양식의 결과를 변수에 할당하지 마십시오. 즉시 다시 읽는 것은 온라인 확인이 아닙니다.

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```
