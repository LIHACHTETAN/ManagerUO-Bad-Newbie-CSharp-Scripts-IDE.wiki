[Українська](API-UO-ClientTargetResponsePresent) · [Русский](RU-API-UO-ClientTargetResponsePresent) · [English](EN-API-UO-ClientTargetResponsePresent) · [Deutsch](DE-API-UO-ClientTargetResponsePresent) · [Français](FR-API-UO-ClientTargetResponsePresent) · [Italiano](IT-API-UO-ClientTargetResponsePresent) · [Español](ES-API-UO-ClientTargetResponsePresent) · [繁體中文](ZH-TW-API-UO-ClientTargetResponsePresent) · [日本語](JA-API-UO-ClientTargetResponsePresent) · [한국어](KO-API-UO-ClientTargetResponsePresent)

# UO.ClientTargetResponsePresent

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Checks whether a response was received to the last local select request.

## Parameters

There are no parameters.

## Return value

int 1 — callback has already responded, including cancellation; 0 - the new selection has not yet been completed. The value 1 does not guarantee the existence of the object: when canceled, ClientTargetResponse returns an empty Array.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- Does not indicate the presence of a server sight and does not describe the WaitTarget queue.
- Reading the result does not reset this flag; it is reset by the next ClientRequest*.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Cancel is a response, but not an object - straight script

**Parameters and execution flow:**

- CancelTarget cancels local selection; callback returns empty result.
- ClientTargetResponsePresent gives 1, but the length of the array is 0. Do not access result[0] without checking the length.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Check readiness after selecting an object - script function

**Parameters and execution flow:**

- Both the readiness of the response and its content are checked. The sign 1 is not a serial object.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

### 3. Cell Selection Readiness Poll - Script Class

**Parameters and execution flow:**

- Polling is limited to five seconds. If there is no response, the cursor is canceled; X/Y/Z fields are read only from the full response.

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
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```
