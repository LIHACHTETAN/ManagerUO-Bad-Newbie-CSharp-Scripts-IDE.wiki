[Українська](API-UO-GetLastMenuItems) · [Русский](RU-API-UO-GetLastMenuItems) · [English](EN-API-UO-GetLastMenuItems) · [Deutsch](DE-API-UO-GetLastMenuItems) · [Français](FR-API-UO-GetLastMenuItems) · [Italiano](IT-API-UO-GetLastMenuItems) · [Español](ES-API-UO-GetLastMenuItems) · [繁體中文](ZH-TW-API-UO-GetLastMenuItems) · [日本語](JA-API-UO-GetLastMenuItems) · [한국어](KO-API-UO-GetLastMenuItems)

# UO.GetLastMenuItems

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetLastMenuItems();
```

Reads the items of the already open old server menu.

## Parameters

There are no parameters.

## Return value

Array of strings. Item name/description lines GetYokoItems. Missing a suitable menu results in an empty array.

## Behavior

- The last photo menu ServerMenus is selected. The command does not open the menu, does not place a hook, and does not select an item. This is not a context menu or a regular server gump.
- The order corresponds to the points of the model. The list is a snapshot; subsequent menu changes do not update the saved array.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Display all items - direct script

**Parameters and execution flow:**

- An empty array is loop safe.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. The first point is the script function

**Parameters and execution flow:**

- The index 0 is read only after checking the size.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Save Snapshot Before Closing - Script Class

**Parameters and execution flow:**

- The array remains available after canceling the server menu.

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
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
