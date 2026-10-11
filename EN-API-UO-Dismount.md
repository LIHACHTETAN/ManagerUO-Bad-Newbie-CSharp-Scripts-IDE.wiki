[Українська](API-UO-Dismount) · [Русский](RU-API-UO-Dismount) · [English](EN-API-UO-Dismount) · [Deutsch](DE-API-UO-Dismount) · [Français](FR-API-UO-Dismount) · [Italiano](IT-API-UO-Dismount) · [Español](ES-API-UO-Dismount) · [繁體中文](ZH-TW-API-UO-Dismount) · [日本語](JA-API-UO-Dismount) · [한국어](KO-API-UO-Dismount)

# UO.Dismount

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Dismount();
```

Requests dismounting if the character is currently mounted.

## Parameters

There are no parameters.

## Return value

void - no return value. Call as a separate line, do not compare the result with 1/true. Check the 25 layer after the server responds.

## Behavior

- The command sends a request to use the protocol object UO (0x06), without mouse emulation. It bypasses the interface's common double-click handler: in war mode, the request is not replaced by an attack.
- The state of the mount is read from the layer 25. It changes after the server data; returning from the command does not confirm the completion of the landing/dismounting.
- Repeated mount/dismount requests are temporarily merged: no new request is sent until a layer change, character change, or 5 seconds have passed. This protects against duplication between scripts.
- If the character is absent, out of game or for a dead character, the request is not sent. The final rules for ownership, availability and seating are determined by the server.
- If layer 25 is empty, there is no prompt and paperdoll does not open. A service boat item with the graphic 0x3E96 does not count as a normal mount for that team.
- UO.Exec("dismount") calls the same handler and uses the same replay protection. You cannot pass parameters in the dismount line: an extra argument causes an error and does not send the request.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Request dismounting - direct script

**Parameters and execution flow:**

- There are no parameters. There is no return value either.

```csharp
UO.Dismount();
```

### 2. Check for presence of mounted item before request - script function

**Parameters and execution flow:**

- ridden — ID of the layer item, not the target for calling Mount again. Dismount takes zero arguments.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ridden = UO.ObjAtLayer(25);
    if (Truth(ridden == 0))
    {
        UO.Print("No loaded mount layer");
        return null;
    }

    UO.Print("Mounted item ID: " + Convert.ToString(ridden));
    UO.Dismount();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Complete Empty Layer Wait Function - Script Class

**Parameters and execution flow:**

- Helper returns true if the layer is already empty or became empty within the expectation. It sends no more than one request.
- This is a check of the client state after the server response, not the return value of UO.Dismount.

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
        var dismounted = await TryDismount();
        UO.Print("Mount layer empty: " + Convert.ToString(dismounted));
        return null;
    }

    async Task<dynamic> TryDismount()
    {
        if (Truth(UO.ObjAtLayer(25) == 0))
        {
            return true;
        }

        UO.Dismount();
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) == 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
