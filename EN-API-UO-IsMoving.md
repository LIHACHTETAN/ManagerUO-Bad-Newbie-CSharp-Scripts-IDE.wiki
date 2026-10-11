[Українська](API-UO-IsMoving) · [Русский](RU-API-UO-IsMoving) · [English](EN-API-UO-IsMoving) · [Deutsch](DE-API-UO-IsMoving) · [Français](FR-API-UO-IsMoving) · [Italiano](IT-API-UO-IsMoving) · [Español](ES-API-UO-IsMoving) · [繁體中文](ZH-TW-API-UO-IsMoving) · [日本語](JA-API-UO-IsMoving) · [한국어](KO-API-UO-IsMoving)

# UO.IsMoving

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.IsMoving();
```

Checks the movement of your character.

## Parameters

There are no parameters.

## Return value

int bool (1/0): 1 - automatic Pathfinder is active or there are still steps in the character’s queue; 0 - both are missing or the character is not loaded. This is not a confirmation of achieving a goal or the number of steps.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active — number 1 or 0; The message text serves as an example of branch processing.
- 1 - automatic Pathfinder is active or there are still steps in the character’s queue; 0 - both are missing or the character is not loaded. This is not a confirmation of achieving a goal or the number of steps.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Checking against the presence of a character is a function of the script

**Parameters and execution flow:**

- The command has no object argument: even after Exists(self), it only reads its own state.
- Exists(self) checks the player's load separately from the requested flag. The world can change between checks.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Notice state change without waiting indefinitely - script class

**Parameters and execution flow:**

- The two calls without arguments read self; UO.Wait(500) - pause for half a second.
- Two flag snapshots are compared. Transitions between shots may be skipped; it is not a subscription to all server events.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
