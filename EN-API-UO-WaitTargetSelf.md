[Українська](API-UO-WaitTargetSelf) · [Русский](RU-API-UO-WaitTargetSelf) · [English](EN-API-UO-WaitTargetSelf) · [Deutsch](DE-API-UO-WaitTargetSelf) · [Français](FR-API-UO-WaitTargetSelf) · [Italiano](IT-API-UO-WaitTargetSelf) · [Español](ES-API-UO-WaitTargetSelf) · [繁體中文](ZH-TW-API-UO-WaitTargetSelf) · [日本語](JA-API-UO-WaitTargetSelf) · [한국어](KO-API-UO-WaitTargetSelf)

# UO.WaitTargetSelf

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.WaitTargetSelf();
```

Prepares a response to the next server target via the alias self.

## Parameters

There are no parameters.

## Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

## Behavior

- The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.
- Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.
- CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.
- Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Prepare target - direct script

**Parameters and execution flow:**

- There are no arguments; self is used.
- The command does not open the sight and perform the action itself.

```csharp
UO.WaitTargetSelf();
```

### 2. Check for presence of selected object - script function

**Parameters and execution flow:**

- self must resolve to the loaded character for this skill.
- The Exists check filters out an unknown object; the choice of object type and skill validity remain script conditions.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Cancel Prepared Target - Script Class

**Parameters and execution flow:**

- IsWaitTargetActive checks the response queue.
- CancelWaitTarget unpreps without closing the already open custom crosshair.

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
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
