[Українська](API-UO-GetWalkUnmountTimer) · [Русский](RU-API-UO-GetWalkUnmountTimer) · [English](EN-API-UO-GetWalkUnmountTimer) · [Deutsch](DE-API-UO-GetWalkUnmountTimer) · [Français](FR-API-UO-GetWalkUnmountTimer) · [Italiano](IT-API-UO-GetWalkUnmountTimer) · [Español](ES-API-UO-GetWalkUnmountTimer) · [繁體中文](ZH-TW-API-UO-GetWalkUnmountTimer) · [日本語](JA-API-UO-GetWalkUnmountTimer) · [한국어](KO-API-UO-GetWalkUnmountTimer)

# UO.GetWalkUnmountTimer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Shows the configured interval of one walking step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.

## Parameters

There are no parameters.

## Return value

int from 400 to 2000 inclusive - configured interval in milliseconds. Default is 400. This is the number of times, not true/false, not ID, and not the number of cells passed.

## Behavior

- The setting applies to walking mode. The standard and minimum allowed value is 400 ms; the upper limit is 2000 ms. The other three modes have separate settings.
- This is the character's local movement interval, not ping, FPS, pathfinding timeout, or measured server step duration. Increasing the number slows down the movement; decreasing below the standard interval does not speed up the sending of packets.
- The team itself does not start moving, does not mount the mount and does not change the walking/running mode. The mode is selected while driving; the speed mode and flight specified by the server are also taken into account by the client.
- The setting is general for the movement of this client: it can be used by manual control, map route and other scripts. Temporarily changing it, keep the previous value and restore it after the operation; do not change one mode at the same time from several procedures.
- Turning and deviating steps are different from normal moves. Server confirmation, communication delays and obstacles may increase the actual time. The client does not send a series of accelerated steps to catch up on missing frames.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check current interval - direct script

**Parameters and execution flow:**

- UO.GetWalkUnmountTimer() is called without arguments. delayMs — walking interval; other modes are not measured here.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

### 2. Estimate the contribution of delays to a short route - scenario function

**Parameters and execution flow:**

- steps=5 is the number of steps to evaluate, not a command parameter. Multiplication gives only the contribution of the configured delays; it is not a promise of arrival time or a route timeout.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

### 3. Remove previously added slowdown - script class

**Parameters and execution flow:**

- previous is compared to 400 ms. The standard interval is set, the other three modes are saved. The character doesn't move anywhere from the challenge itself.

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
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
