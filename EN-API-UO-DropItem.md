[Українська](API-UO-DropItem) · [Русский](RU-API-UO-DropItem) · [English](EN-API-UO-DropItem) · [Deutsch](DE-API-UO-DropItem) · [Français](FR-API-UO-DropItem) · [Italiano](IT-API-UO-DropItem) · [Español](ES-API-UO-DropItem) · [繁體中文](ZH-TW-API-UO-DropItem) · [日本語](JA-API-UO-DropItem) · [한국어](KO-API-UO-DropItem)

# UO.DropItem

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

Resets an item previously successfully picked up by Drag/DragItem in the same runtime.

## Parameters

- `MoveIntoID` — Serial destination, backpack or set name AddObject. The number 0 means earth. Use backpack rather than self: This low-level argument resolves self to the character's serial.
- `X` — For a container — place inside the gump (-1/65535 automatically); for the earth - world X.
- `Y` — For a container — place inside the gump (-1/65535 automatically); for the earth - world Y.
- `Z` — Reset height; in the container usually 0, on the ground the actual Z point.

## Return value

int 1 - the reset has been sent and the cursor is marked Dropped; 0 - There was no successful DragItem, the cursor has changed/not accessible or the assignment is invalid. Metadata object? compatibility does not change this result. This is not a quantity or serial.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- All four arguments are required. This option does not retake the item; Drop and MoveItem perform a complete transfer over serial.
- It is checked that it is the item memorized by this runtime that is being held. An item taken by someone else or taken by hand should not be dropped accidentally.
- After sending, the capture memory is cleared. Setting GrabDelay adds a pause to the script flow. Server failure is possible after return.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Automatic backpack space - direct script

**Parameters and execution flow:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Successful capture is verified before release.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Space inside the chest - script function

**Parameters and execution flow:**

- chest is specified via AddObject. X=60/Y=70 — coordinates in his gump.
- amount=10 refers to Drag, DropItem does not have its own amount.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Place on the ground under the character - scenario class

**Parameters and execution flow:**

- MoveIntoID=0 clearly selects land.
- X/Y/Z is the world point, not the coordinates of the container.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
