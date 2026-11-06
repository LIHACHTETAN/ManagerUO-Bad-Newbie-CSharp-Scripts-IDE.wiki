[Українська](API-UO-ProfileName) · [Русский](RU-API-UO-ProfileName) · [English](EN-API-UO-ProfileName) · [Deutsch](DE-API-UO-ProfileName) · [Français](FR-API-UO-ProfileName) · [Italiano](IT-API-UO-ProfileName) · [Español](ES-API-UO-ProfileName) · [繁體中文](ZH-TW-API-UO-ProfileName) · [日本語](JA-API-UO-ProfileName) · [한국어](KO-API-UO-ProfileName)

# UO.ProfileName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.ProfileName();
```

Reads the name of the current profile.

## Parameters

There are no parameters.

## Return value

string — text of the bridge field.ProfileName; without available data, an empty string is possible. This is not a connection sign and is not a numeric ID.

## Behavior

- ExecuteClientApiCompatibility returns bridge.ProfileName without changing the profile or server selection.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ProfileName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the name of the current profile.

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility returns bridge.ProfileName without changing the profile or server selection.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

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
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

### `UO.ProfileName()` — `UO.ProfileName()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeprofilename): `bridge.ProfileName`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
