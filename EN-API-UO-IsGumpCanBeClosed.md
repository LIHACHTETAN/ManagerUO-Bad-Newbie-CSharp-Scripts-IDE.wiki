[Українська](API-UO-IsGumpCanBeClosed) · [Русский](RU-API-UO-IsGumpCanBeClosed) · [English](EN-API-UO-IsGumpCanBeClosed) · [Deutsch](DE-API-UO-IsGumpCanBeClosed) · [Français](FR-API-UO-IsGumpCanBeClosed) · [Italiano](IT-API-UO-IsGumpCanBeClosed) · [Español](ES-API-UO-IsGumpCanBeClosed) · [繁體中文](ZH-TW-API-UO-IsGumpCanBeClosed) · [日本語](JA-API-UO-IsGumpCanBeClosed) · [한국어](KO-API-UO-IsGumpCanBeClosed)

# UO.IsGumpCanBeClosed

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.IsGumpCanBeClosed(object? arg0);
```

Checks whether local right-click closing of server gump is allowed.

## Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

## Return value

int — 1, if the window exists and CanCloseWithRightClick is enabled; otherwise 0. This is not a result of closing or the presence of a Cancel button.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- NoClose prohibits CloseSimpleGump; the ability to send ButtonID to the server is a separate action.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Conditional close - direct script

**Parameters and execution flow:**

- 0 — window index. Verification and closure are different challenges; the index may change between them.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Show Close Disable - Script Function

**Parameters and execution flow:**

- closable=0 on an existing window means the window cannot be closed, not the absence of the window.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Invalid index - script class

**Parameters and execution flow:**

- -1 is not valid for this index command and gives 0; this is not the last window selection.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```
