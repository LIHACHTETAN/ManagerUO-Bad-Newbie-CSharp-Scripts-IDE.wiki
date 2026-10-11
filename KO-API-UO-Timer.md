[Українська](API-UO-Timer) · [Русский](RU-API-UO-Timer) · [English](EN-API-UO-Timer) · [Deutsch](DE-API-UO-Timer) · [Français](FR-API-UO-Timer) · [Italiano](IT-API-UO-Timer) · [Español](ES-API-UO-Timer) · [繁體中文](ZH-TW-API-UO-Timer) · [日本語](JA-API-UO-Timer) · [한국어](KO-API-UO-Timer)

# UO.Timer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Timer();
```

현재 런타임의 실행 시간을 10분의 1초 단위로 읽습니다. 자신의 지연 및 동작 표시에 적합합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int 0..2147483647; 단위는 100 ms입니다. 399ms 3에서 반환됩니다. 이것은 true/false나 남은 충전량이 아닌 시계 판독값입니다.

## 동작

- 매개변수도 없고 인수가 포함된 형식도 없습니다. 빈 괄호는 시간만 읽습니다. 호출은 기다리지 않고 타이머를 시작하거나 게임에 패킷을 보내지 않습니다.
- 원본은 이 런타임 인스턴스에 속합니다. 새로운 실행 프로시저는 새로운 시계를 받을 수 있습니다. 서로 다른 실행의 값을 비교하거나 절대 날짜로 저장할 수 없습니다. UO.Wait 및 스크립트 일시중지 중에 실시간이 계속 표시됩니다.
- 10분의 1의 소수 부분은 삭제됩니다. 약 2485.5일 후에 그 숫자는 2147483647에 도달하고 넘치지 않고 그대로 유지됩니다.
- 이는 스킬/주문의 서버 쿨다운이나 성공 확인이 아닌 지연입니다. 이 명령을 사용하면 이동, 주문 또는 스크립트에 대한 서버 제한을 ​​우회할 수 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 작업 기간 측정 - 직접 스크립트

**매개변수와 실행 흐름:**

- WaitAsync(250) 요청 250 ms; 실제 지연 시간은 더 길어질 수 있습니다. 두 표시의 차이를 10.0로 나누어 초를 구합니다. 표시단계 UO.Timer - 100 ms.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 2. 이미 요청된 십자선 대기 시간을 3초로 제한 - 스크립트 기능

**매개변수와 실행 흐름:**

- 한계 30는 이 함수의 단위로 제공됩니다. UO.Wait(50)는 검사 사이에 실행을 해제합니다. UO.Targeting 시력의 존재를 읽습니다. 예제는 캐스팅하거나 타겟팅하지 않습니다. 시야가 나타나지 않으면 사이클이 종료됩니다.
- 카운터가 한계 int에서 정지하더라도 상한을 추가로 확인하면 대기가 종료됩니다. 스코프 상태는 반복적으로 판독되며 판독 간에 변경될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 사용자 정의 재시도 간격 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- IntervalPassed(시작됨,현재,간격)은 Main 아래에 완전히 정의되어 있습니다. 간격=5 — 이 시계 단위의 0.5초입니다. 음의 간격, 반전 및 상한의 int는 false를 제공합니다. 간격을 달성하면 정확히 true가 제공됩니다.
- 이는 스킬/주문의 서버 쿨다운이나 성공 확인이 아닌 지연입니다. 이 명령을 사용하면 이동, 주문 또는 스크립트에 대한 서버 제한을 ​​우회할 수 없습니다.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
