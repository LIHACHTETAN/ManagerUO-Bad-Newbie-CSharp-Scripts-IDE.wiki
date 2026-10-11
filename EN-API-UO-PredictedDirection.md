[Українська](API-UO-PredictedDirection) · [Русский](RU-API-UO-PredictedDirection) · [English](EN-API-UO-PredictedDirection) · [Deutsch](DE-API-UO-PredictedDirection) · [Français](FR-API-UO-PredictedDirection) · [Italiano](IT-API-UO-PredictedDirection) · [Español](ES-API-UO-PredictedDirection) · [繁體中文](ZH-TW-API-UO-PredictedDirection) · [日本語](JA-API-UO-PredictedDirection) · [한국어](KO-API-UO-PredictedDirection)

# UO.PredictedDirection

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.PredictedDirection();
```

Reads the predicted direction side after the character's already queued steps.

## Parameters

There are no parameters.

## Return value

int direction 0..7, without run bit. 0 - north or absence of character.

## Behavior

- Only the function shown in the syntax is UO without arguments. There are no target, serial, type, target, distance or timeout parameters. A non-bool number, ID, or a tile notation: 1 does not mean achieving the goal.
- GetEndPosition reads the X/Y/Z/direction of the last already added Mobile.Step. When the queue is empty, reads the character's current position/direction. This is an O(1) read: the step is not retrieved, the motion and packet are not sent, the route is not calculated, the command does not wait for an achievement.
- World directions: 0 north, 1 northeast, 2 east, 3 southeast, 4 south, 5 southwest, 6 west, 7 northwest. The screen is isometric. Direction.Mask removes the running flag; speed does not return.
- This is a local forecast, not a confirmed arrival. New/completed steps, server failure, queue clearing or teleport can change it. Individual component calls are not atomic; an X match does not prove a Y/Z match or server confirmation.
- Invoke performs a read on the game thread; The worker thread is waiting for the manager to process the request. Canceling the script interrupts the wait. Pauses and additional network requests are not added.
- External implementations of IApiBridge without IPredictedMovementBridge retain a fallback reading of the current coordinates/direction. Classic UO implements a queue-aware interface.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read one component - direct script

**Parameters and execution flow:**

- predicted saves one call without arguments; Convert.ToString formats the number for the log.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

### 2. Observe forecast change - script function

**Parameters and execution flow:**

- UO.Wait(100) pauses the example for 100 ms. before and after can coincide even with an intermediate movement; these readings do not start a movement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Complete Comparison Function - Script Class

**Parameters and execution flow:**

- expected - an example of coordinates/height/direction, not an argument to the native command. PredictionEquals checks UO.Self(), reads the value once and returns 1 (condition met) if equal, otherwise 0 (condition not met). The entire function code is shown below Main. The coincidence of one component does not mean arrival.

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
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
