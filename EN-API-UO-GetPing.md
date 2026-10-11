[Українська](API-UO-GetPing) · [Русский](RU-API-UO-GetPing) · [English](EN-API-UO-GetPing) · [Deutsch](DE-API-UO-GetPing) · [Français](FR-API-UO-GetPing) · [Italiano](IT-API-UO-GetPing) · [Español](ES-API-UO-GetPing) · [繁體中文](ZH-TW-API-UO-GetPing) · [日本語](JA-API-UO-GetPing) · [한국어](KO-API-UO-GetPing)

# UO.GetPing

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetPing();
int UO.GetPing(object? arg0);
```

Reads the game server response delay. Without argument, uses the last dimension; with a timeout requests a fresh response.

## Parameters

- `timeout` — timeout / timeoutMS — waiting time for one attempt in milliseconds, converted to int. A negative value is limited to zero. With 0 the request can be sent, but there is no expectation of a response; It's not an infinite timeout.

## Return value

int, milliseconds. Value >= 0 – measurement; 0 ms are also acceptable. -1 - no measurement: for a form with an argument, the request was not completed or the response was not received on time. This is NOT bool; 0 cannot be considered a failure and -1 a success.

## Behavior

- GetPing() does not send anything and immediately reads the last ServerPing. The old value by itself does not prove that the connection is now working. This is the last server echo measurement, not the smoothed/backup TCP indicator ping and not the ICMP Ping(host). GetPing(timeout) waits for a new response and then reads the last server measurement.
- Waiting delays the calling script rather than confirming the game action. The command does not reconnect and does not change network settings. The server may not respond to echo: failure in itself does not prove the connection has broken. The timing also depends on the flow scheduling; Don't call active checking on every frame. Stopping the script interrupts the wait.
- [UO.GetPing](EN-API-UO-GetPing) · [UO.CheckLag](EN-API-UO-CheckLag) · [UO.IsOnline](EN-API-UO-IsOnline)

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. GetPing - 1 - direct script

**Parameters and execution flow:**

- Read cache without new network request. The example selects 50 or 200 ms to wait for the script itself at a threshold of 250 ms. The unknown dimension is processed separately. These numbers are an example setting, not a universal server limit.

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

### 2. GetPing — 2 — script function

**Parameters and execution flow:**

- 1000 — maximum wait for a fresh response in milliseconds. At -1 the procedure ends. If the measurement is successful, Hiding is requested; an echo response does not prove successful use of the skill.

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

### 3. GetPing - 3 - scenario class

**Parameters and execution flow:**

- MeanPing(samples, timeoutMs) shown in full: 3 attempts at 500 ms; unsuccessful measurements are excluded from the average. If there are no successful ones, -1 is returned. samples limited to 1–10; UO.Wait(100) reduces the request rate between attempts.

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
