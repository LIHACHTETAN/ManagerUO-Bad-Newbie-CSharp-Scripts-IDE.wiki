[Українська](API-UO-TargetToXYZ) · [Русский](RU-API-UO-TargetToXYZ) · [English](EN-API-UO-TargetToXYZ) · [Deutsch](DE-API-UO-TargetToXYZ) · [Français](FR-API-UO-TargetToXYZ) · [Italiano](IT-API-UO-TargetToXYZ) · [Español](ES-API-UO-TargetToXYZ) · [繁體中文](ZH-TW-API-UO-TargetToXYZ) · [日本語](JA-API-UO-TargetToXYZ) · [한국어](KO-API-UO-TargetToXYZ)

# UO.TargetToXYZ

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.TargetToXYZ(object? arg0, object? arg1, object? arg2);
```

Immediately responds to an already active server target with tile coordinates.

## Parameters

- `X` — World X coordinate on the current map, 0..65535. This is not a screen pixel or gump coordinate.
- `x` — World X coordinate on the current map, 0..65535. This is not a screen pixel or gump coordinate.
- `Y` — World Y coordinate on the current map, 0..65535.
- `y` — World Y coordinate on the current map, 0..65535.
- `Z` - Height of the game point, for a network target use -128..127. This is not a floor or a layer of equipment.
- `z` - Height of the game point, for a network target use -128..127. This is not a floor or a layer of equipment.

## Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

## Behavior

- Without an active server cursor, it does nothing and does not create a deferred response. For preliminary preparation, use WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Local ClientRequest* and other callback sights are not processed by this command.
- A target with graphic=0 requires a crosshair; The object sight does not accept the ground.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Reply to open sight - direct script

**Parameters and execution flow:**

- The parameters set an example of a real point: replace the coordinates and graphic with the desired values.
- Nothing is added to the future target cursor queue.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. First wait for sight - script function

**Parameters and execution flow:**

- 3000 — maximum wait in milliseconds; The action that requested the sight must be performed previously.
- The command is called only after the sight appears; the game action may then end in server failure.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Check for deferred response - script class

**Parameters and execution flow:**

- CancelTarget closes the old sight and clears the queue.
- In the absence of a new target cursor, the challenge does not create anticipation. The queue output remains 0 unless another script has changed it.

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```
