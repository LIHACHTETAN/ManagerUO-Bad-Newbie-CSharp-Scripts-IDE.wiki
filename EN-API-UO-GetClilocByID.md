[Українська](API-UO-GetClilocByID) · [Русский](RU-API-UO-GetClilocByID) · [English](EN-API-UO-GetClilocByID) · [Deutsch](DE-API-UO-GetClilocByID) · [Français](FR-API-UO-GetClilocByID) · [Italiano](IT-API-UO-GetClilocByID) · [Español](ES-API-UO-GetClilocByID) · [繁體中文](ZH-TW-API-UO-GetClilocByID) · [日本語](JA-API-UO-GetClilocByID) · [한국어](KO-API-UO-GetClilocByID)

# UO.GetClilocByID

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

Translates the cliloc template from game files and substitutes the passed parameters.

## Parameters

- `ClilocID` - Required int - ID localized message, not a serial object and not a graphic. For example, the number from row[0] of the result GetTooltipRec.
- `Params` — Mandatory Array<string> of substitutions in order ~1_...~, ~2_...~. One scalar value is allowed: it becomes an array of one string. For a template without parameters, you can pass an empty string. The #number element refers to another cliloc. Elements are converted to strings; It's preferable to pass strings explicitly.

## Return value

string - translated template with substitutions from Params. If there is no cliloc loader, an empty string is returned. If ID is unknown, loaded ClilocLoader returns the diagnostic text MegaCliloc: missing with this number and substituted parameters. Does not return cliloc ID or a success sign.

## Behavior

- For object properties, first GetTooltipRec(ObjID): message number and object are different ID. For ready-made text of all properties, use GetTooltip(ObjID).

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Template without wildcards - direct script

**Parameters and execution flow:**

- ClilocID=1042971 — example number; replace with what you need. Params is an empty string passed as a single empty value.
- For a pattern without wildcard markers, an empty parameter does not change the text. If the template expects data, pass an array as in the following example.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

### 2. Pass two values ​​- script function

**Parameters and execution flow:**

- ClilocID=1042971 is an example of a template. args[0] and args[1] occupy the positions of the first and second parameters.
- The index variable declaration[1] creates two elements: 0 through 1. Use the ID template, which expects appropriate parameters.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

### 3. Translate first real property - script class

**Parameters and execution flow:**

- The first argument is clilocID properties; the second is its ready-made array of Params.
- The presence of at least one record is checked. All parameters are received from the server and transmitted along with their ID.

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
