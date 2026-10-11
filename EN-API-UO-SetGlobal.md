[Українська](API-UO-SetGlobal) · [Русский](RU-API-UO-SetGlobal) · [English](EN-API-UO-SetGlobal) · [Deutsch](DE-API-UO-SetGlobal) · [Français](FR-API-UO-SetGlobal) · [Italiano](IT-API-UO-SetGlobal) · [Español](ES-API-UO-SetGlobal) · [繁體中文](ZH-TW-API-UO-SetGlobal) · [日本語](JA-API-UO-SetGlobal) · [한국어](KO-API-UO-SetGlobal)

# UO.SetGlobal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetGlobal(object? arg0, object? arg1);
void UO.SetGlobal(object? arg0, object? arg1, object? arg2);
```

Writes a named script setting for later reading via UO.GetGlobal. A repeated entry replaces the value of the same key.

## Parameters

- `name` — Name in short form. Case is important: "Loot" and "loot" are different keys. This is not a file path.
- `GlobalRegion` - GlobalRegion - custom area label, VarName - name inside it; both are converted to strings. In this form, the case of both parts is not important. The labels 0 and 1 are valid, but do NOT enable cross-profile sharing and do NOT select server storage. Do not use the U+001F control delimiter in these names.
- `VarName` - GlobalRegion - custom area label, VarName - name inside it; both are converted to strings. In this form, the case of both parts is not important. The labels 0 and 1 are valid, but do NOT enable cross-profile sharing and do NOT select server storage. Do not use the U+001F control delimiter in these names.

## Return value

void - no return value. Call as a separate line, without assigning the result and comparing with true.

## Behavior

- The short form and the region form are two independent stores in the current runtime state. SetGlobal("x", value) does not write to GetGlobal(0, "x"). The snapshot includes both stores, but the call itself does not save the file: writing to disk is done by the profile saving mechanism. The other profile does not automatically receive these values. Global var/variable declaration and GList are separate mechanisms.
- The retained "N/A" (short form) and "" (regional form) are indistinguishable from the absence of one GetGlobal. For settings, select valid values ​​other than the absence marker, or create a separate presence key. Check the string first, then convert the number.
- [UO.GetGlobal](EN-API-UO-GetGlobal) · [UO.SetGlobal](EN-API-UO-SetGlobal) · [UO.GListGet](EN-API-UO-GListGet)
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. SetGlobal - 1 - direct script

**Parameters and execution flow:**

- Delay: manual.delay - name; 350/600 - milliseconds. GetGlobal reads the line, IsNumeric checks it before Val. UO.Wait pauses only this script. The example does not change the network speed.

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2. SetGlobal — 2 — script function

**Parameters and execution flow:**

- Mode: manual and gather - different area labels; mode - key. Reading MANUAL/MODE finds manual/mode. Only hide mode triggers the Hiding skill; SetGlobal itself does nothing in the game.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetGlobal - 3 - scenario class

**Parameters and execution flow:**

- ReadDelay(name, fallback) is shown in full: returns spare 350 ms for missing, non-numeric, or outside the range 50–5000 setting. The cycle is limited to three waiting attempts, not infinite.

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
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
