[Українська](API-UO-Picking) · [Русский](RU-API-UO-Picking) · [English](EN-API-UO-Picking) · [Deutsch](DE-API-UO-Picking) · [Français](FR-API-UO-Picking) · [Italiano](IT-API-UO-Picking) · [Español](ES-API-UO-Picking) · [繁體中文](ZH-TW-API-UO-Picking) · [日本語](JA-API-UO-Picking) · [한국어](KO-API-UO-Picking)

# UO.Picking

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Picking();
```

Checks whether the client's cursor is occupied by a picked up item.

## Parameters

There are no parameters.

## Return value

int 1 - ItemHold.Enabled set; 0 - not installed. This is a client state, not ID or server delivery confirmation. An object picked up by a mouse or other script is taken into account.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- Reading does not pick up or drop an object.
- For your own transfer, also check the result of Drag/DragItem; someone else's busy cursor does not mean that the desired item was successfully taken.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Show status - direct script

**Parameters and execution flow:**

- There are no arguments.
- 1 or 0 is displayed.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

### 2. Check occupied hands before grip - script function

**Parameters and execution flow:**

- One Drag argument means the entire stack and timeout=0.
- Picking checks the client's shared cursor. Do not run two independent migrations at the same time.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
```

### 3. Wait for free cursor with limit - script class

**Parameters and execution flow:**

- The check is repeated up to twenty times with pauses of 50 ms.
- The command does not release the cursor or cancel someone else's move.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
