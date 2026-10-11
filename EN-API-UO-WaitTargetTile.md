[Українська](API-UO-WaitTargetTile) · [Русский](RU-API-UO-WaitTargetTile) · [English](EN-API-UO-WaitTargetTile) · [Deutsch](DE-API-UO-WaitTargetTile) · [Français](FR-API-UO-WaitTargetTile) · [Italiano](IT-API-UO-WaitTargetTile) · [Español](ES-API-UO-WaitTargetTile) · [繁體中文](ZH-TW-API-UO-WaitTargetTile) · [日本語](JA-API-UO-WaitTargetTile) · [한국어](KO-API-UO-WaitTargetTile)

# UO.WaitTargetTile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.WaitTargetTile(object? arg0);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

Prepares a coordinate target with optional tile graphics.

## Parameters

- `selector` - Only in one-argument form: the string "lasttile" repeating the stored point.
- `type` — Graphic/type tile, 0..65535, not serial. Zero indicates a coordinate target with no specified graphics. Present in four-argument form; in the form x/y/z is equal to 0.
- `X` — World X coordinate on the current map, 0..65535. This is not a screen pixel or gump coordinate.
- `x` — World X coordinate on the current map, 0..65535. This is not a screen pixel or gump coordinate.
- `Y` — World Y coordinate on the current map, 0..65535.
- `y` — World Y coordinate on the current map, 0..65535.
- `Z` - Height of the game point, for a network target use -128..127. This is not a floor or a layer of equipment.
- `z` - Height of the game point, for a network target use -128..127. This is not a floor or a layer of equipment.

## Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

## Behavior

- The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.
- Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.
- CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.
- Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Coordinates without graphic - direct script

**Parameters and execution flow:**

- x=1445, y=1690, z=0; the missing type is 0.
- This is the point of the world. The command does not move the character or place the item in the gump.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

### 2. Explicitly specify the graphic of the tile - script function

**Parameters and execution flow:**

- type=0x0CCA — example graphics; use the actual type of the selected tile. x/y/z is its world position.
- Graphic and coordinates must describe the desired map object; the server checks the validity of the target.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

### 3. Repeat saved point of last target - script class

**Parameters and execution flow:**

- selector only allows the lasttile string, not case sensitive. Another string or number in one-argument form causes an error.
- The last fields of the tile in TargetManager are used. Before the first choice, they can be zero: first select the desired point in the game. Three or four arguments allow you to set it explicitly.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```
