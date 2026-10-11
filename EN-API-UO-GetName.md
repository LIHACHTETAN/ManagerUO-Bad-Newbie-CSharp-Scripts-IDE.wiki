[Українська](API-UO-GetName) · [Русский](RU-API-UO-GetName) · [English](EN-API-UO-GetName) · [Deutsch](DE-API-UO-GetName) · [Français](FR-API-UO-GetName) · [Italiano](IT-API-UO-GetName) · [Español](ES-API-UO-GetName) · [繁體中文](ZH-TW-API-UO-GetName) · [日本語](JA-API-UO-GetName) · [한국어](KO-API-UO-GetName)

# UO.GetName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetName();
string UO.GetName(object? arg0);
```

Reads the name of an item or character known to the client.

## Parameters

- `id` — Serial/ID of the object, not the graphic/type. A number, a hex string, the standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse, or the name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.
- `ObjID` — Serial/ID of the object, not the graphic/type. A number, a hex string, the standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse, or the name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.

## Return value

string — object name. An unknown object or a name that has not yet been obtained results in the empty string "". This is not serial, not type, or the complete list of properties from the tooltip.

## Behavior

- The latest data already known to the client is read; the update request is not sent to the server.
- An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and conditions for a specific action.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Print character name - direct script

**Parameters and execution flow:**

- Without an argument, self is used.
- The result is the text of the name, it can be displayed directly.

```csharp
var name = UO.GetName();
UO.Print(name);
```

### 2. Process unknown target name - script function

**Parameters and execution flow:**

- lasttarget — object alias. GetName does not open a new target.
- An empty name does not prove the absence of an object: first, information about serial could have come without a name.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Compare name case insensitive - script class

**Parameters and execution flow:**

- ToLowerInvariant converts the string to lowercase for comparison.
- The name is set by the server and can be localized. To filter by graphic type, use FindType/GetGraphic.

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
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
