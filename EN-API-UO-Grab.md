[Українська](API-UO-Grab) · [Русский](RU-API-UO-Grab) · [English](EN-API-UO-Grab) · [Deutsch](DE-API-UO-Grab) · [Français](FR-API-UO-Grab) · [Italiano](IT-API-UO-Grab) · [Español](ES-API-UO-Grab) · [繁體中文](ZH-TW-API-UO-Grab) · [日本語](JA-API-UO-Grab) · [한국어](KO-API-UO-Grab)

# UO.Grab

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

Transfers an item to the specified/receiving container, or opens the item selection.

## Parameters

- `id` — Serial/alias of the item. Without arguments, interactive selection begins; with one argument exactly 1 the unit of this item is taken.
- `item` — Serial/alias of the item. Without arguments, interactive selection begins; with one argument exactly 1 the unit of this item is taken.
- `ObjID` — Serial/alias of the item. Without arguments, interactive selection begins; with one argument exactly 1 the unit of this item is taken.
- `amount` - In forms 2..4 - quantity as the first argument, then item. 0 means the entire stack according to the rules MoveItem; do not change the order with the Grab(item) form.
- `Count` - In forms 2..4 - quantity as the first argument, then item. 0 means the entire stack according to the rules MoveItem; do not change the order with the Grab(item) form.
- `container` - Forms 3/4 only: Explicit assignment. Without it - state.ReceivingContainer, if >0, otherwise backpack. The lines self/my/backpack in the destination mean backpack; ground - ground.
- `timeout` — 4 form only, milliseconds. Sent to CompactMoveItem awaiting confirmation; The ground coordinates are taken from self, the container - 0xFFFF/0xFFFF/0.

## Return value

Numeric flag int: 1 — interactive selection accepted, or transfer accepted/confirmed according to the selected form; 0 - failure/no suitable item. A no-argument result does not mean that the item has already been transferred.

## Behavior

- CompactGrab retains the historical form Grab(item)=1 unit. Forms without timeout use CompactMoveItem without forcing a confirmation wait; the form with timeout specifies UO.Wait=true.
- Serial 0 immediately gives 0. Unresolved/inappropriate objects are checked further by MoveItem. Server rules, stack amount and current container affect the result. Three/four arguments are not drop coordinates.
- amount<=0 requests the entire stack. In a form with timeout, a negative pause becomes 0, but at least one local check is performed; between checks UO.Wait(10). Partial transfer is confirmed by a decrease in the initial quantity, complete transfer is confirmed by the assignment and for ground X/Y/Z. This is an observation of the state of the world, not a fresh protocol response from the ID request; an already suitable state can give 1 immediately. Timeout gives 0 even though the request may have already been sent.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Transfers an item to the specified/receiving container, or opens the item selection.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- CompactGrab retains the historical form Grab(item)=1 unit. Forms without timeout use CompactMoveItem without forcing a confirmation wait; the form with timeout specifies UO.Wait=true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Serial 0 immediately gives 0. Unresolved/inappropriate objects are checked further by MoveItem. Server rules, stack amount and current container affect the result. Three/four arguments are not drop coordinates.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
