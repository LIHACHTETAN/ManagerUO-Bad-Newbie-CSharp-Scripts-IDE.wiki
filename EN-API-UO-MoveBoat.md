[Українська](API-UO-MoveBoat) · [Русский](RU-API-UO-MoveBoat) · [English](EN-API-UO-MoveBoat) · [Deutsch](DE-API-UO-MoveBoat) · [Français](FR-API-UO-MoveBoat) · [Italiano](IT-API-UO-MoveBoat) · [Español](ES-API-UO-MoveBoat) · [繁體中文](ZH-TW-API-UO-MoveBoat) · [日本語](JA-API-UO-MoveBoat) · [한국어](KO-API-UO-MoveBoat)

# UO.MoveBoat

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Requests the direction and speed of the boat.

## Parameters

- `Direction` - int, low 3 bits specify the direction 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` - int, limited to 0..255 and reduced to byte; 0—stop request. Protocol code, not speed in cells/second.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). The current boat and control rights are determined by the client/server.
- Does not move the character through Pathfinder, does not wait for a step, and does not return boat coordinates. The server may reject the request.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the direction and speed of the boat.

```csharp
UO.MoveBoat(0, 1);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). The current boat and control rights are determined by the client/server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not move the character through Pathfinder, does not wait for a step, and does not return boat coordinates. The server may reject the request.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```
