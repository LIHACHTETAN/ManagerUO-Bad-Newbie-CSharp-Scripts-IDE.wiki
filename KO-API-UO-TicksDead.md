[Українська](API-UO-TicksDead) · [Русский](RU-API-UO-TicksDead) · [English](EN-API-UO-TicksDead) · [Deutsch](DE-API-UO-TicksDead) · [Français](FR-API-UO-TicksDead) · [Italiano](IT-API-UO-TicksDead) · [Español](ES-API-UO-TicksDead) · [繁體中文](ZH-TW-API-UO-TicksDead) · [日本語](JA-API-UO-TicksDead) · [한국어](KO-API-UO-TicksDead)

# UO.TicksDead

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.TicksDead();
```

처음으로 인지된 죽음을 읽거나 표시합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int — UO.Timer 런타임 시작 후 10분의 1초, 처음에는 0입니다. 사망자 수나 사망 기간이 아닙니다.

## 동작

- 호출할 때마다 bridge.Dead()!=0 및 ticksDead==0이면 Timer()가 저장됩니다. 그렇지 않으면 이전 ticksDead을 반환합니다. 부활 후에는 이 방법으로 필드가 재설정되지 않습니다.
- 이는 서버 이벤트가 발생한 정확한 시간이 아니라 사망이 관측된 시점의 첫 번째 호출 TicksDead 표시입니다. 처음 10분의 1초 안에 0 값을 재설정할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처음으로 인지된 죽음을 읽거나 표시합니다.

```csharp
UO.Print(UO.TicksDead());
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 호출할 때마다 bridge.Dead()!=0 및 ticksDead==0이면 Timer()가 저장됩니다. 그렇지 않으면 이전 ticksDead을 반환합니다. 부활 후에는 이 방법으로 필드가 재설정되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 서버 이벤트가 발생한 정확한 시간이 아니라 사망이 관측된 시점의 첫 번째 호출 TicksDead 표시입니다. 처음 10분의 1초 안에 0 값을 재설정할 수 있습니다.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```
