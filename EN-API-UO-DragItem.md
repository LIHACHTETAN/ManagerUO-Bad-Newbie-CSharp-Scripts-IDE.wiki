[Українська](API-UO-DragItem) · [Русский](RU-API-UO-DragItem) · [English](EN-API-UO-DragItem) · [Deutsch](DE-API-UO-DragItem) · [Français](FR-API-UO-DragItem) · [Italiano](IT-API-UO-DragItem) · [Español](ES-API-UO-DragItem) · [繁體中文](ZH-TW-API-UO-DragItem) · [日本語](JA-API-UO-DragItem) · [한국어](KO-API-UO-DragItem)

# UO.DragItem

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.DragItem(object? arg0, object? arg1);
```

Picks up a specific item and remembers it for DropItem this runtime.

## Parameters

- `ObjID` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `Count` — Number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove.

## Return value

int 1 — the client accepted the rise; 0 - item not found or PickUp refused. Compatibility metadata object? does not mean an arbitrary result type. This is not serial.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- Both arguments are required. There is no built-in waiting for confirmation; the Drag(id,amount,timeout) form adds a wait for local Picking.
- After a successful capture, complete action DropItem. An item manually picked up by the mouse does not set the DragItem memory of this runtime.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Raise the entire stack - direct script

**Parameters and execution flow:**

- ObjID=loot via AddObject, Count=0 is the entire stack.
- The second team drops the same picked up item.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Raise five units - script function

**Parameters and execution flow:**

- Replace ObjID with your serial. Count=5 refers to the units of one stack.
- The location 44/55 is inside the backpack gump.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Show Failed Capture - Script Class

**Parameters and execution flow:**

- picked — int 1/0.
- Don't call DropItem after a failed capture: the cursor may belong to another activity.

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
