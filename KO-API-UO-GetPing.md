[Українська](API-UO-GetPing) · [Русский](RU-API-UO-GetPing) · [English](EN-API-UO-GetPing) · [Deutsch](DE-API-UO-GetPing) · [Français](FR-API-UO-GetPing) · [Italiano](IT-API-UO-GetPing) · [Español](ES-API-UO-GetPing) · [繁體中文](ZH-TW-API-UO-GetPing) · [日本語](JA-API-UO-GetPing) · [한국어](KO-API-UO-GetPing)

# UO.GetPing

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetPing();
int UO.GetPing(object? arg0);
```

게임 서버 응답 지연을 읽습니다. 인수가 없으면 마지막 차원을 사용합니다. 시간 초과가 발생하면 새로운 응답을 요청합니다.

## 매개변수

- `timeout` - 시간 초과 / timeoutMS - 한 번의 시도에 대한 대기 시간(밀리초)으로, int로 변환됩니다. 음수 값은 0으로 제한됩니다. 0를 사용하면 요청이 전송될 수 있지만 응답을 기대할 수는 없습니다. 무한정 타임아웃이 아닙니다.

## 반환값

int, 밀리초. 값 >= 0 – 측정; 0 ms도 허용됩니다. -1 - 측정 없음: 인수가 있는 양식의 경우 요청이 완료되지 않았거나 응답이 제때에 수신되지 않았습니다. 이것은 bool이 아닙니다. 0는 실패로 간주할 수 없으며 -1는 성공으로 간주할 수 있습니다.

## 동작

- GetPing()는 아무 것도 보내지 않고 즉시 마지막 ServerPing을 읽습니다. 이전 값 자체로는 연결이 현재 작동하고 있음을 증명하지 않습니다. 이것은 평활화/백업 TCP 표시기 ping 및 ICMP Ping(호스트)이 아닌 마지막 서버 에코 측정입니다. GetPing(timeout)은 새로운 응답을 기다린 후 마지막 서버 측정값을 읽습니다.
- 기다리면 게임 동작을 확인하는 대신 호출 스크립트가 지연됩니다. 이 명령은 다시 연결되지 않으며 네트워크 설정을 변경하지 않습니다. 서버가 에코에 응답하지 않을 수 있습니다. 실패 자체로는 연결이 끊어졌다는 것을 증명할 수 없습니다. 타이밍은 흐름 일정에 따라 달라집니다. 모든 프레임에서 활성 검사를 호출하지 마세요. 스크립트를 중지하면 대기가 중단됩니다.
- [UO.GetPing](KO-API-UO-GetPing) · [UO.CheckLag](KO-API-UO-CheckLag) · [UO.IsOnline](KO-API-UO-IsOnline)

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. GetPing - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 새로운 네트워크 요청 없이 캐시를 읽습니다. 이 예에서는 50 또는 200ms를 선택하여 250ms 임계값에서 스크립트 자체를 기다립니다. 알 수 없는 차원은 별도로 처리됩니다. 이 숫자는 범용 서버 제한이 아닌 예시 설정입니다.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GetPing — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 1000 — 새로운 응답을 기다리는 최대 시간(밀리초)입니다. -1에서 절차가 종료됩니다. 측정이 성공하면 Hiding이 요청됩니다. 에코 응답은 해당 스킬의 성공적인 사용을 증명하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GetPing - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- MeanPing(샘플, timeoutMs) 전체가 표시됨: 3는 500ms를 시도합니다. 실패한 측정은 평균에서 제외됩니다. 성공한 것이 없으면 -1가 반환됩니다. 샘플은 1–10로 제한됩니다. UO.Wait(100)는 시도 간 요청 비율을 줄입니다.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
