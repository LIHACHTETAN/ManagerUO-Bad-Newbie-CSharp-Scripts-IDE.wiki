[Українська](API-UO-StealthCnt) · [Русский](RU-API-UO-StealthCnt) · [English](EN-API-UO-StealthCnt) · [Deutsch](DE-API-UO-StealthCnt) · [Français](FR-API-UO-StealthCnt) · [Italiano](IT-API-UO-StealthCnt) · [Español](ES-API-UO-StealthCnt) · [繁體中文](ZH-TW-API-UO-StealthCnt) · [日本語](JA-API-UO-StealthCnt) · [한국어](KO-API-UO-StealthCnt)

# UO.StealthCnt

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.StealthCnt();
```

캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int — IsHidden 호출 간 누적 합계 max(abs(deltaX),abs(deltaY)). 이는 보장된 서버 스텔스 단계 수나 남은 한도가 아닙니다.

## 동작

- 플레이어가 없거나 플레이어가 숨겨져 있지 않으면 count=0를 재설정하고 현재 X/Y(또는 -1)을 저장합니다. 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋을 추가하고 좌표를 업데이트합니다.
- 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z을 변경해도 카운터가 증가하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

```csharp
UO.Print(UO.StealthCnt());
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 플레이어가 없거나 플레이어가 숨겨져 있지 않으면 count=0를 재설정하고 현재 X/Y(또는 -1)을 저장합니다. 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋을 추가하고 좌표를 업데이트합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z을 변경해도 카운터가 증가하지 않습니다.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
