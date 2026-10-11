[Українська](API-UO-GetGumpsCount) · [Русский](RU-API-UO-GetGumpsCount) · [English](EN-API-UO-GetGumpsCount) · [Deutsch](DE-API-UO-GetGumpsCount) · [Français](FR-API-UO-GetGumpsCount) · [Italiano](IT-API-UO-GetGumpsCount) · [Español](ES-API-UO-GetGumpsCount) · [繁體中文](ZH-TW-API-UO-GetGumpsCount) · [日本語](JA-API-UO-GetGumpsCount) · [한국어](KO-API-UO-GetGumpsCount)

# UO.GetGumpsCount

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetGumpsCount();
```

Returns the number of active server gumps.

## Parameters

There are no parameters.

## Return value

int >= 0 — number of windows, not the index of the last window. 0 — the list is empty.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check for windows - direct script

**Parameters and execution flow:**

- There are no arguments. count=0 means there are no server windows in the current list.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. List ID - script function

**Parameters and execution flow:**

- i is the index with 0. The resulting ID identifies window types rather than positions in the list.
- If windows change during the walk, the list needs to be re-read; count does not block the interface.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Read last element of list - script class

**Parameters and execution flow:**

- count-1 is the last index of the current list, not a guarantee of the newest window. info is empty if the window disappeared before reading.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
