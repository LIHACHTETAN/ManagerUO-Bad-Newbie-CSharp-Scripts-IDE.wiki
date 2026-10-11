[Українська](API-UO-WaitForClientTargetResponse) · [Русский](RU-API-UO-WaitForClientTargetResponse) · [English](EN-API-UO-WaitForClientTargetResponse) · [Deutsch](DE-API-UO-WaitForClientTargetResponse) · [Français](FR-API-UO-WaitForClientTargetResponse) · [Italiano](IT-API-UO-WaitForClientTargetResponse) · [Español](ES-API-UO-WaitForClientTargetResponse) · [繁體中文](ZH-TW-API-UO-WaitForClientTargetResponse) · [日本語](JA-API-UO-WaitForClientTargetResponse) · [한국어](KO-API-UO-WaitForClientTargetResponse)

# UO.WaitForClientTargetResponse

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.WaitForClientTargetResponse(object? arg0);
```

Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.

## Parameters

- `MaxWaitTimeMS` — Maximum time in milliseconds. 0 and negative values ​​give one check, without waiting indefinitely.

## Return value

int 1 - response has already been received, including cancellation; 0 - timeout has expired. For 1, still check the length of ClientTargetResponse. With 0 the cursor itself does not close automatically.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- The wait occurs in the script thread at intervals of up to 25 ms and is interrupted by stopping the script.
- Without the previous ClientRequest* the new selection does not start.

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

### 2. Read the coordinates of the selected tile - script function

**Parameters and execution flow:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. The world tile has a serial result[0] equal to 0.
- Type, coordinates and serial are separate fields. There is no static layer index in this array.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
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

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Separate timeout from full response structure - script class

**Parameters and execution flow:**

- The timeout is specified in milliseconds. A successful wait means a response, the content of which must be checked separately.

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
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```
