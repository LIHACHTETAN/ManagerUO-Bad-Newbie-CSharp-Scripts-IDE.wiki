[Українська](API-UO-CancelTarget) · [Русский](RU-API-UO-CancelTarget) · [English](EN-API-UO-CancelTarget) · [Deutsch](DE-API-UO-CancelTarget) · [Français](FR-API-UO-CancelTarget) · [Italiano](IT-API-UO-CancelTarget) · [Español](ES-API-UO-CancelTarget) · [繁體中文](ZH-TW-API-UO-CancelTarget) · [日本語](JA-API-UO-CancelTarget) · [한국어](KO-API-UO-CancelTarget)

# UO.CancelTarget

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.CancelTarget();
```

Cancels the active cursor and clears prepared crosshair responses.

## Parameters

There are no parameters.

## Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

## Behavior

- Replies already sent to the server are not recalled.
- The local callback target is canceled; For an active server target, a target cancellation is sent.
- The queue is common to the client: its clearing applies to the prepared responses of all procedures.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CancelTarget");
UO.CancelTarget();
```

### 1. Unprepare - direct script

**Parameters and execution flow:**

- There are no arguments.
- The deferred response to self is removed.

```csharp
UO.WaitTargetSelf();
UO.CancelTarget();
```

### 2. Replace a previously prepared point - script function

**Parameters and execution flow:**

- 1445/1690/0 is an example of a new point in the world.
- Old answers are removed before setting a new goal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelTarget();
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
            UO.CancelTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

### `UO.CancelTarget()` — `UO.CancelTarget()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](EN-Runtime-Helpers-1#helper-114c01138961e82b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](EN-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](EN-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](EN-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Targeting cancelled")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget()

        {

            var waitTargetQueue = bridge.GetWaitTargetQueue();

            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)

            {

                bridge.CancelTarget();

                SystemMessage("Targeting cancelled");

            }

            else

                SystemMessage("Error: no target to cancel");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
