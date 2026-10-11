[Українська](API-UO-AddUserStatic) · [Русский](RU-API-UO-AddUserStatic) · [English](EN-API-UO-AddUserStatic) · [Deutsch](DE-API-UO-AddUserStatic) · [Français](FR-API-UO-AddUserStatic) · [Italiano](IT-API-UO-AddUserStatic) · [Español](ES-API-UO-AddUserStatic) · [繁體中文](ZH-TW-API-UO-AddUserStatic) · [日本語](JA-API-UO-AddUserStatic) · [한국어](KO-API-UO-AddUserStatic)

# UO.AddUserStatic

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Adds a custom static entry to the local script state. Numeric graphic is used for local obstacle checking by pathfinder; the object is not created on the server. A two-argument call with unnumbered text preserves legacy values ​​and does not add static to the pathfinder.

## Parameters

- `StaticItem` — numeric graphic or legacy text value.
- `WorldNum` - index of the card for recording or local static.
- `graphic` - ID statics from `0` to `65535`.
- `z` — height. When added to pathfinder, the value is limited to the signed byte range.
- `hue` - hue; when added, limited to the range from `0` to `65535`.
- `map` — map index; for manager processing, the range is limited to `0`–`255`.
- `x` — World X custom statics; int. The manager accepts coordinates within the currently loaded map.
- `y` — World Y custom statics; int. The manager accepts coordinates within the currently loaded map.

## Return value

Positive ID of the created entry. For the six-parameter form, negative `graphic`, `x`, `y` or `map`, as well as `graphic` above `65535` result in `-1`. ID can be passed to `UO.UserStaticExists`, `UO.RemoveUserStatic` or used to check/delete a legacy record. The returned ID by itself does not confirm that the static will be visible or applied on the server.

## Behavior

- - `UO.AddUserStatic('tree', 0)` - since `tree` is not a number, saves a pair of original values ​​as a legacy record in the runtime state; pathfinder doesn't use it.
- A two-parameter call with a numeric graphic adds that graphic's static to the character's current coordinates, with the character's `z` and hue `0`.
- The six-parameter call adds a static with the given graphic, coordinates, height, hue and map. Pathfinding only takes it into account on the active map and according to the graphic flags in the client tiledata.

These entries are local to the script client: they do not create a game object, make a network request, or modify shard data.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Save the pair as legacy data; text StaticItem does not create an obstacle to the pathfinder. - direct script

**Parameters and execution flow:**

- Save the pair as legacy data; text StaticItem does not create an obstacle to the pathfinder.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

### 2. A numeric graphic is added to the character's position on the current map. - script function

**Parameters and execution flow:**

- A numeric graphic is added to the character's position on the current map.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

### 3. Explicitly add a local static graphic at the specified position and to the specified map. - script class

**Parameters and execution flow:**

- Explicitly add a local static graphic at the specified position and to the specified map.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```
