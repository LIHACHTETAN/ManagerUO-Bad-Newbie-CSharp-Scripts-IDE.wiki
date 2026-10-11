[Українська](API-UO-NumGumpRadiobutton) · [Русский](RU-API-UO-NumGumpRadiobutton) · [English](EN-API-UO-NumGumpRadiobutton) · [Deutsch](DE-API-UO-NumGumpRadiobutton) · [Français](FR-API-UO-NumGumpRadiobutton) · [Italiano](IT-API-UO-NumGumpRadiobutton) · [Español](ES-API-UO-NumGumpRadiobutton) · [繁體中文](ZH-TW-API-UO-NumGumpRadiobutton) · [日本語](JA-API-UO-NumGumpRadiobutton) · [한국어](KO-API-UO-NumGumpRadiobutton)

# UO.NumGumpRadiobutton

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.NumGumpRadiobutton(object? arg0, object? arg1, object? arg2);
```

Sets the state of a radio button in a server gump by index.

## Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.
- `RadiobuttonID` - int - the exact ID element from the gump description. This is not the element's serial number; the missing ID is not replaced with an index.
- `Value` — int — 1 enable/select, 0 disable. Numeric non-zero values, true and checked are also recognized. 0 and 1 are recommended.

## Return value

int (bool) — 1, if the required element is found and its final value matches the specified one; 0 if the index is invalid, the ID/element type is missing, or if the field has not taken an exact value. Re-setting an already set value is also successful.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Changes the local state. The fields and checked radio buttons are sent followed by the button response.
- Selecting a radio button deselects the adjacent radio button of the same group; regular checkboxes are independent.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Set the value and check the result - direct script

**Parameters and execution flow:**

- 0 — window index; 33 — exact RadiobuttonID; 1 - new value. Replace 33 with ID from your gump.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Clear Value - Script Function

**Parameters and execution flow:**

- 0 clears the field or unchecks it. The success of the change is returned, not the new value of the field.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

### 3. Fill Before Reply - Script Class

**Parameters and execution flow:**

- 100 - example of server ButtonID confirmation; it needs to be replaced ID of your window. 0 to SendGumpSelect(0,100) is the window index.
- The answer can close the gump and change the indexes. sent means local sending, the result of an operation not confirmed by the server.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
