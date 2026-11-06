[Українська](API-UO-TicksSkill) · [Русский](RU-API-UO-TicksSkill) · [English](EN-API-UO-TicksSkill) · [Deutsch](DE-API-UO-TicksSkill) · [Français](FR-API-UO-TicksSkill) · [Italiano](IT-API-UO-TicksSkill) · [Español](ES-API-UO-TicksSkill) · [繁體中文](ZH-TW-API-UO-TicksSkill) · [日本語](JA-API-UO-TicksSkill) · [한국어](KO-API-UO-TicksSkill)

# UO.TicksSkill

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.TicksSkill();
```

Reads the saved mark TicksSkill.

## Parameters

There are no parameters.

## Return value

int — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

## Behavior

- Returns the field ticksSkill. It is updated by the successfully accepted UseSkill/UseSkillAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtimes.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.TicksSkill();
UO.Print("TicksSkill: " + Convert.ToString(result));
```

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the saved mark TicksSkill.

```csharp
var stamp = UO.TicksSkill();
UO.Print(stamp);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Returns the field ticksSkill. It is updated by the successfully accepted UseSkill/UseSkillAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksSkill();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtimes.

## Skills

[Skills](EN-Skill-Catalog)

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
        var before = UO.TicksSkill();
        UO.Wait(250);
        var after = UO.TicksSkill();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

### `UO.TicksSkill()` — `UO.TicksSkill()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksSkill`](EN-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoticksskill).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TicksSkill() => ticksSkill;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
