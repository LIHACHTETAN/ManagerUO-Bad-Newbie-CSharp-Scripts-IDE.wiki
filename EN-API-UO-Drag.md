[Українська](API-UO-Drag) · [Русский](RU-API-UO-Drag) · [English](EN-API-UO-Drag) · [Deutsch](DE-API-UO-Drag) · [Français](FR-API-UO-Drag) · [Italiano](IT-API-UO-Drag) · [Español](ES-API-UO-Drag) · [繁體中文](ZH-TW-API-UO-Drag) · [日本語](JA-API-UO-Drag) · [한국어](KO-API-UO-Drag)

# UO.Drag

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

Raises a specific item to the cursor; a separate four-argument form drags the mouse in a Windows window.

## Parameters

- `id` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `amount` — Number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. If absent, equals 0.
- `timeout` - Optional third argument: wait for the observed Picking until the specified number of milliseconds; default is 0. A negative value is equivalent to 0.
- `fromX` — Four int form only: the initial X of the mouse in client window pixels.
- `fromY` — Initial mouse Y in client window pixels.
- `toX` — The ending X of the mouse in pixels.
- `toY` — The ending Y of the mouse in pixels.

## Return value

With 1..3 int arguments: 1 — the lift request was accepted by the client (with timeout>0 a busy cursor was also observed); 0 — lift rejected or timeout expired. If four arguments are null: there is no return value. This is not a ID item.

## Behavior

- For game transfer, the preferred form is id[,amount[,timeout]] followed by DropItem or a single MoveItem.
- The fromX/fromY/toX/toY form uses Windows mouse events: move, press, move, release. It has no server confirmation and depends on the actual content/focus of the window.
- A busy cursor does not equal a successful transfer to the destination. Capture and release are separate actions.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Pick up the entire stack and put it in your backpack - direct script

**Parameters and execution flow:**

- loot - serial via AddObject. amount=0 means the entire stack; -1/-1 sets the automatic place in the gump.
- DropItem finishes capturing the same runtime. One means the request was sent, not the server's confirmation.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Take part of stack with limited wait - script function

**Parameters and execution flow:**

- amount=10 — up to ten units of one stack; timeout=500 ms.
- 44/55 - coordinates inside the backpack, not the map. If the item cannot be taken, DropItem is not called.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Check busy hands before grip - script class

**Parameters and execution flow:**

- One Drag argument means the entire stack and timeout=0.
- Picking checks the client's shared cursor. Do not run two independent migrations at the same time.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Four mouse coordinates - direct script

**Parameters and execution flow:**

- These are the window pixels: start (100,120), end (260,180). There is no serial, amount or timeout here.
- Use only when the desired elements are in these places; For items, serial addressing is more reliable.

```csharp
UO.Drag(100, 120, 260, 180);
```
