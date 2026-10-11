[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

Without an argument, opens a list of active server gumps; with an argument - a detailed inspector of the selected gump.

## Parameters

- `gump` - Optional window selector. int or numeric string: Looks for an exact GumpID/serial match first, then the index with 0. -1 is the gump selected by this script, and if it is not there, the last one in the current list. Other negative int retain the 32-bit ID. This is a selector, as opposed to the strict GumpIndex in NumGump*.

## Return value

void - returns nothing. The result cannot be interpreted as server confirmation or bool.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- The inspector shows serial/GumpID, position, dimensions, pages, buttons and their ButtonID, switches, input fields and control tree. Text can be selected and copied.
- InfoGump without arguments uses the selected/last window. InfoGumps without arguments shows the table of indices and ID of all windows. The argument for both commands opens a detailed inspector of one window.
- Opening the detailed inspector makes the gump being examined selected for SendGumpSelect(buttonId). If there is no window, a message is displayed; this does not return bool.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Open inspector - direct script

**Parameters and execution flow:**

- There are no arguments: InfoGump shows the selected/last window, InfoGumps shows the list of windows.

```csharp
UO.InfoGumps();
```

### 2. Explore specific ID - script function

**Parameters and execution flow:**

- 0x87654321 is an example of ID with the most significant bit. It is compared exactly and not replaced by the last window.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

### 3. View the list, then a specific window - script class

**Parameters and execution flow:**

- The first call shows the list. Then the GumpID of the first window is read and the detailed inspector is opened; if ID are the same, the first match will be selected.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
