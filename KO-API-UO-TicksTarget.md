[Українська](API-UO-TicksTarget) · [Русский](RU-API-UO-TicksTarget) · [English](EN-API-UO-TicksTarget) · [Deutsch](DE-API-UO-TicksTarget) · [Français](FR-API-UO-TicksTarget) · [Italiano](IT-API-UO-TicksTarget) · [Español](ES-API-UO-TicksTarget) · [繁體中文](ZH-TW-API-UO-TicksTarget) · [日本語](JA-API-UO-TicksTarget) · [한국어](KO-API-UO-TicksTarget)

# UO.TicksTarget

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.TicksTarget();
```

WaitTargetObject/WaitTargetTile 및 해당 호출 셸을 통해 대상의 마지막 프로비저닝 타임스탬프를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int — 준비 시점의 UO.Timer 값(런타임 시작부터 10분의 1초 단위). 첫 번째 훈련 전 - 0. 이는 대기 시간도 아니고 밀리초도 아니고 ID 목표도 아닌 표시입니다.

## 동작

- 즉시 TargetToObject/TargetToTile/TargetToXYZ 대기열을 준비하지 않고 이 표시를 업데이트하지 않습니다.
- 일부 검색 명령은 브리지를 통해 직접 답변을 제공합니다. TicksTarget는 목표 변경의 표준시가 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 준비의 순간을 기억하다 - 직접 대본

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. WaitTargetSelf 고도를 업데이트합니다.
- 스탬프는 10분의 1초 단위로 측정됩니다.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

### 2. 경과 시간 계산 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait=250 밀리초.
- 표시의 불연속성으로 인해 경과 시간은 일반적으로 250가 아닌 2 또는 3입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. 숫자 serial - 시나리오 클래스에 대해 동일한 시간 보장

**매개변수와 실행 흐름:**

- 캐릭터의 selfId - int serial.
- 숫자 형식은 문자열 형식과 마찬가지로 표시를 업데이트합니다. TicksTarget에는 매개변수가 없습니다.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```
