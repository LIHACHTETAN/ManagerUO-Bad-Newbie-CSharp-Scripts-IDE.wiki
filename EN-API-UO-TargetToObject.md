[Українська](API-UO-TargetToObject) · [Русский](RU-API-UO-TargetToObject) · [English](EN-API-UO-TargetToObject) · [Deutsch](DE-API-UO-TargetToObject) · [Français](FR-API-UO-TargetToObject) · [Italiano](IT-API-UO-TargetToObject) · [Español](ES-API-UO-TargetToObject) · [繁體中文](ZH-TW-API-UO-TargetToObject) · [日本語](JA-API-UO-TargetToObject) · [한국어](KO-API-UO-TargetToObject)

# UO.TargetToObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.TargetToObject(object? objID);
```

Immediately responds to an already active server target serial object.

## Parameters

- `objID` — Serial/ID of an item or character, number or hex/decimal string, self/backpack/lasttarget/lastobject or saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0.

## Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

## Behavior

- Without an active server cursor, it does nothing and does not create a deferred response. For preliminary preparation, use WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Local ClientRequest* and other callback sights are not processed by this command.
- The server determines whether the target is valid. For serial not in memory, ID is sent with zero graphics/coordinate fields.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.TargetToObject");
UO.TargetToObject("self");
```

### 1. Reply to open sight - direct script

**Parameters and execution flow:**

- The parameters define the character itself.
- Nothing is added to the future target cursor queue.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. First wait for sight - script function

**Parameters and execution flow:**

- 3000 — maximum wait in milliseconds; The action that requested the sight must be performed previously.
- The command is called only after the sight appears; the game action may then end in server failure.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToObject("self");
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Check for deferred response - script class

**Parameters and execution flow:**

- CancelTarget closes the old sight and clears the queue.
- In the absence of a new target cursor, the challenge does not create anticipation. The queue output remains 0 unless another script has changed it.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.CancelTarget();
        UO.TargetToObject("self");
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

### `UO.TargetToObject(objID)` — `UO.TargetToObject(Any)`

**Parameters:** `objID` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-a5d9c9fbd6ef904b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToObject`](EN-Runtime-Helpers-A#helper-a85a2a8befb4e862): `bridge.TargetToObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
