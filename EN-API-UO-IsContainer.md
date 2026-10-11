[Українська](API-UO-IsContainer) · [Русский](RU-API-UO-IsContainer) · [English](EN-API-UO-IsContainer) · [Deutsch](DE-API-UO-IsContainer) · [Français](FR-API-UO-IsContainer) · [Italiano](IT-API-UO-IsContainer) · [Español](ES-API-UO-IsContainer) · [繁體中文](ZH-TW-API-UO-IsContainer) · [日本語](JA-API-UO-IsContainer) · [한국어](KO-API-UO-IsContainer)

# UO.IsContainer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.IsContainer(object? arg0);
```

Checks the Container flag in the tiledata of the graphic type of the loaded item.

## Parameters

- `ObjID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target.

## Return value

int 1 - a known item has a container attribute in its graphic data. int 0 - there is no such attribute, the object is mobile, unknown or deleted. This is not the number of things in the container, not a sign of an open gump, and not confirmation of access to the contents.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check last used item - direct script

**Parameters and execution flow:**

- item is the serial of lastobject, not its type.
- The command reads only the container attribute and does not open it.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Select container before search - script function

**Parameters and execution flow:**

- bag must be selected in advance and the contents must be known to the client.
- FindType receives gold type, any hue and serial container. An empty result does not prove that the server container is empty.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Separately check the presence and classification - scenario class

**Parameters and execution flow:**

- Exists and IsContainer answer different questions about the same serial.
- If tiledata is unsuitable or not yet available, the classification may differ from what is expected; do not use it as a check for chest rights.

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
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```
