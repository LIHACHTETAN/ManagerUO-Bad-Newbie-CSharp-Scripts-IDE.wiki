[Українська](API-UO-ClientRequestObjectTarget) · [Русский](RU-API-UO-ClientRequestObjectTarget) · [English](EN-API-UO-ClientRequestObjectTarget) · [Deutsch](DE-API-UO-ClientRequestObjectTarget) · [Français](FR-API-UO-ClientRequestObjectTarget) · [Italiano](IT-API-UO-ClientRequestObjectTarget) · [Español](ES-API-UO-ClientRequestObjectTarget) · [繁體中文](ZH-TW-API-UO-ClientRequestObjectTarget) · [日本語](JA-API-UO-ClientRequestObjectTarget) · [한국어](KO-API-UO-ClientRequestObjectTarget)

# UO.ClientRequestObjectTarget

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ClientRequestObjectTarget();
```

Opens a local crosshair for manually selecting an item or character.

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

### 1. Select an item or character - direct script

**Parameters and execution flow:**

- 5000 — click waiting timeout in milliseconds. The new query resets the previous result.
- An array of five fields indicates the selected object. result[0] is serial, not type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Cancel is a response, but not an object - script function

**Parameters and execution flow:**

- CancelTarget cancels local selection; callback returns empty result.
- ClientTargetResponsePresent gives 1, but the length of the array is 0. Do not access result[0] without checking the length.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Select Object and Save Named Reference - Script Class

**Parameters and execution flow:**

- The response contains five fields; serial is in result[0]. Timeout and cancellation do not produce a usable serial.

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```
