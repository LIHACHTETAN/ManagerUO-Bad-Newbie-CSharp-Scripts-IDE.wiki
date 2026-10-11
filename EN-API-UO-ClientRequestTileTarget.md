[Українська](API-UO-ClientRequestTileTarget) · [Русский](RU-API-UO-ClientRequestTileTarget) · [English](EN-API-UO-ClientRequestTileTarget) · [Deutsch](DE-API-UO-ClientRequestTileTarget) · [Français](FR-API-UO-ClientRequestTileTarget) · [Italiano](IT-API-UO-ClientRequestTileTarget) · [Español](ES-API-UO-ClientRequestTileTarget) · [繁體中文](ZH-TW-API-UO-ClientRequestTileTarget) · [日本語](JA-API-UO-ClientRequestTileTarget) · [한국어](KO-API-UO-ClientRequestTileTarget)

# UO.ClientRequestTileTarget

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ClientRequestTileTarget();
```

Opens a local crosshair for manually selecting a point/tile or object.

## Parameters

There are no parameters.

## Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

## Behavior

- The previous result of this runtime is reset. The command returns immediately, without waiting for a click.
- The result is read ClientTargetResponse after WaitForClientTargetResponse or ClientTargetResponsePresent.
- Stopping a running procedure removes the target cursor belonging to it in the nearest frame. If another request has already replaced the cursor, canceling it is not affected.
- One client interface crosshair cannot be used simultaneously for two independent manual selections. Do not start a new request until the previous one has been processed.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read the coordinates of the selected tile - direct script

**Parameters and execution flow:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. The world tile has a serial result[0] equal to 0.
- Type, coordinates and serial are separate fields. There is no static layer index in this array.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Save the coordinates of the selected cell - script function

**Parameters and execution flow:**

- For a cell, X/Y/Z are in the fields 2/3/4. Global stores strings; graphic and serial do not replace coordinates here.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

### 3. Abort local cell selection - script class

**Parameters and execution flow:**

- CancelTarget overrides the local cursor. The presence of a callback after cancellation does not mean the presence of a successful selection.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```
