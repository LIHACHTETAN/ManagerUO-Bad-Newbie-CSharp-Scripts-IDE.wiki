[Українська](API-UO-CheckLag) · [Русский](RU-API-UO-CheckLag) · [English](EN-API-UO-CheckLag) · [Deutsch](DE-API-UO-CheckLag) · [Français](FR-API-UO-CheckLag) · [Italiano](IT-API-UO-CheckLag) · [Español](ES-API-UO-CheckLag) · [繁體中文](ZH-TW-API-UO-CheckLag) · [日本語](JA-API-UO-CheckLag) · [한국어](KO-API-UO-CheckLag)

# UO.CheckLag

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? arg0);
int UO.CheckLag(object? arg0, object? arg1);
```

Checks whether a fresh response from the game server has been received within the allotted time. Convenient before continuing the script after a network delay.

## Parameters

- `timeout` — timeout / timeoutMS — waiting time for one attempt in milliseconds, converted to int. A negative value is limited to zero. With 0 the request can be sent, but there is no expectation of a response; It's not an infinite timeout.
- `timeoutMS` — timeout / timeoutMS — waiting time for one attempt in milliseconds, converted to int. A negative value is limited to zero. With 0 the request can be sent, but there is no expectation of a response; It's not an infinite timeout.
- `retries` - retries - TOTAL number of attempts, not the number of additional repetitions. Converts to int and is limited from below to one. For example, (250, 3) - up to three attempts at 250 ms; a successful response completes the check early.

## Return value

Numeric flag int: 1 (condition met) - fresh response received; 0 (condition not met) - the request is impossible or the time limit has expired. Single parameter registration object? actually returns this int. This is not the ping value or the number of attempts.

## Behavior

- CheckLag() makes one attempt, waiting up to 10000 ms. CheckLag(timeoutMS) - one attempt with the specified expectation. CheckLag(timeout, retries) repeats the check until success or the total number of attempts is exhausted.
- Waiting delays the calling script rather than confirming the game action. The command does not reconnect and does not change network settings. The server may not respond to echo: failure in itself does not prove the connection has broken. The timing also depends on the flow scheduling; Don't call active checking on every frame. Stopping the script interrupts the wait.
- [UO.GetPing](EN-API-UO-GetPing) · [UO.CheckLag](EN-API-UO-CheckLag) · [UO.IsOnline](EN-API-UO-IsOnline)

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. CheckLag - 1 - direct script

**Parameters and execution flow:**

- A form without parameters can wait up to 10 seconds. true means a fresh echo response. Hiding is called by a separate command and can be overridden by game mechanics.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. CheckLag — 2 — script function

**Parameters and execution flow:**

- 250 — waiting for one attempt, 3 — total attempts. If successful, no further attempts are made; with 0 the script does not continue. This is not a 250 ms ping measurement or three additional repeats.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. CheckLag - 3 - scenario class

**Parameters and execution flow:**

- CanContinue(timeoutMs, attempts) first checks UO.IsOnline, then the latest answer. false and 0 are equivalent for this predicate. 500 ms and 2 attempts are specified separately; The function does not trigger automatic reconnection.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
