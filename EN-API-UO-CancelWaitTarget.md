[Українська](API-UO-CancelWaitTarget) · [Русский](RU-API-UO-CancelWaitTarget) · [English](EN-API-UO-CancelWaitTarget) · [Deutsch](DE-API-UO-CancelWaitTarget) · [Français](FR-API-UO-CancelWaitTarget) · [Italiano](IT-API-UO-CancelWaitTarget) · [Español](ES-API-UO-CancelWaitTarget) · [繁體中文](ZH-TW-API-UO-CancelWaitTarget) · [日本語](JA-API-UO-CancelWaitTarget) · [한국어](KO-API-UO-CancelWaitTarget)

# UO.CancelWaitTarget

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.CancelWaitTarget();
```

Clears prepared crosshair responses.

## Parameters

There are no parameters.

## Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

## Behavior

- Replies already sent to the server are not recalled.
- The open cursor remains active; it can be processed manually later.
- The queue is common to the client: its clearing applies to the prepared responses of all procedures.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Unprepare - direct script

**Parameters and execution flow:**

- There are no arguments.
- The deferred response to self is removed.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

### 2. Replace a previously prepared point - script function

**Parameters and execution flow:**

- 1445/1690/0 is an example of a new point in the world.
- Old answers are removed before setting a new goal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

### 3. Refuse after timeout - script class

**Parameters and execution flow:**

- UO.Wait=1000 ms is a limitation of this example.
- The remaining queue is checked, not the success of the skill. If there is no server crosshair, the next foreign command will not receive the old response.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
