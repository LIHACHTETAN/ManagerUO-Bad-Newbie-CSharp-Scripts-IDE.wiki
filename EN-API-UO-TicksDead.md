[Українська](API-UO-TicksDead) · [Русский](RU-API-UO-TicksDead) · [English](EN-API-UO-TicksDead) · [Deutsch](DE-API-UO-TicksDead) · [Français](FR-API-UO-TicksDead) · [Italiano](IT-API-UO-TicksDead) · [Español](ES-API-UO-TicksDead) · [繁體中文](ZH-TW-API-UO-TicksDead) · [日本語](JA-API-UO-TicksDead) · [한국어](KO-API-UO-TicksDead)

# UO.TicksDead

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.TicksDead();
```

Reads or marks a noticed death for the first time.

## Parameters

There are no parameters.

## Return value

int — UO.Timer in tenths of a second from the start of runtime, initially 0. Not the number of deaths and not the duration of death.

## Behavior

- On each call, if bridge.Dead()!=0 and ticksDead==0, saves Timer(). Otherwise it returns the previous ticksDead. After revival, the field is not reset by this method.
- This is the mark of the first call TicksDead at the time of the observed death, not the exact time of the server event. In the first tenth of a second, the value of 0 can be reset.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads or marks a noticed death for the first time.

```csharp
UO.Print(UO.TicksDead());
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- On each call, if bridge.Dead()!=0 and ticksDead==0, saves Timer(). Otherwise it returns the previous ticksDead. After revival, the field is not reset by this method.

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

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is the mark of the first call TicksDead at the time of the observed death, not the exact time of the server event. In the first tenth of a second, the value of 0 can be reset.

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
