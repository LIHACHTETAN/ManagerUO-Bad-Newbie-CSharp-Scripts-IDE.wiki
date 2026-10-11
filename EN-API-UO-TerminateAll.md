[Українська](API-UO-TerminateAll) · [Русский](RU-API-UO-TerminateAll) · [English](EN-API-UO-TerminateAll) · [Deutsch](DE-API-UO-TerminateAll) · [Français](FR-API-UO-TerminateAll) · [Italiano](IT-API-UO-TerminateAll) · [Español](ES-API-UO-TerminateAll) · [繁體中文](ZH-TW-API-UO-TerminateAll) · [日本語](JA-API-UO-TerminateAll) · [한국어](KO-API-UO-TerminateAll)

# UO.TerminateAll

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.TerminateAll();
```

## Parameters

There are no parameters.

## Return value

void: no result. The command requests the cancellation of all current runs and returns control to the calling code if it has not been canceled itself. Worker threads are cleaned up after their cancellation checks are triggered.

## Behavior

- The exact syntax is UO.TerminateAll(), with no space inside the name and no arguments. UO.Terminate("all") is supported as a compatible alternative notation.
- Stops running procedures, manually paused and breakpointed procedures, built-in waits, and registered delayed runs. Calling back when there is no work is safe.
- Removing local sights and automatic routes takes into account their owners. The remaining route of the stopped script is canceled on the game thread; the user's new route that replaced it is saved. Already sent motion packages are not cancelled.
- Cancel does not roll back actions already sent to the server. Third-party native plugin code without cancellation support cannot be safely destroyed along with the stream. New explicit starts after command execution are allowed; when the checkbox is enabled, they wait for space to become free in the sense that the attempt is skipped rather than queued until the cleanup is completed.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Stop all scripts from checking inside a working script - direct script

**Parameters and execution flow:**

- TerminateAll has no parameters. Condition UO.Dead() checks for the character's death before the next iteration.
- When the condition is met, both the current Main and the remaining runs C# are canceled. The Print message is located before the stop because after it the code for this procedure stops.
- WaitAsync(250) specifies the pause 250 milliseconds between checks in this example. The stop command does not change the length of normal script pauses.

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Compatible form with all - script function

**Parameters and execution flow:**

- This alternative notation uses UO.Terminate with one parameter subrutineName="all". This is the equivalent of UO.TerminateAll().
- The string all is a special value, not the name of the procedure that needs to be declared. EmergencyStop is also cancelled.
- For the emergency game key, use the one-line command from the first example: the separate procedure EmergencyStop is itself subject to the prohibition of parallel runs.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

### 3. Stop general operation if a required object becomes unavailable - script class

**Parameters and execution flow:**

- GetSerial stores the serial of the required object, here its own backpack. Exists=0 means that this object is currently unknown to the client.
- TerminateAll is called without arguments only when the selected condition is violated. This policy stops all procedures, not just work on a given backpack.
- First, the reason for the stop is displayed. Once a cancellation request is made, the current procedure is also terminated; the next action cannot be counted on.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Stop all work after losing connection - direct script

**Parameters and execution flow:**

- If there is no connection, all starts are stopped. The command does not return the number of canceled scripts and also cancels the current run.

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```
