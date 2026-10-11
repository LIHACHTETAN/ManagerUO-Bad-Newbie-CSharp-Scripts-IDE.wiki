[Українська](API-UO-Mount) · [Русский](RU-API-UO-Mount) · [English](EN-API-UO-Mount) · [Deutsch](DE-API-UO-Mount) · [Français](FR-API-UO-Mount) · [Italiano](IT-API-UO-Mount) · [Español](ES-API-UO-Mount) · [繁體中文](ZH-TW-API-UO-Mount) · [日本語](JA-API-UO-Mount) · [한국어](KO-API-UO-Mount)

# UO.Mount

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

Requests to mount the selected mount/item.

## Parameters

- `mount` — Optional serial target. Without an argument, LastTarget is taken. This is ID, not graphic/type. A live mobile must be loaded and located no further than one cell; the item must be in the character's inventory (for example, an ethereal mount). An arbitrary item in the inventory does not become mountable: the server decides.

## Return value

void - no return value. Call as a separate line, do not compare the result with 1/true. Check the 25 layer after the server responds.

## Behavior

- The command sends a request to use the protocol object UO (0x06), without mouse emulation. It bypasses the interface's common double-click handler: in war mode, the request is not replaced by an attack.
- The state of the mount is read from the layer 25. It changes after the server data; returning from the command does not confirm the completion of the landing/dismounting.
- Repeated mount/dismount requests are temporarily merged: no new request is sent until a layer change, character change, or 5 seconds have passed. This protects against duplication between scripts.
- If the character is absent, out of game or for a dead character, the request is not sent. The final rules for ownership, availability and seating are determined by the server.
- If the character is already mounted, the target is 0/self, destroyed, dead, or unavailable under the specified conditions, the request is not sent. The object on the ground is rejected.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Landing on lasttarget without parameters - direct script

**Parameters and execution flow:**

- No arguments: LastTarget is used. Print does not confirm the server's consent.

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Pass explicit ID and check layer - script function

**Parameters and execution flow:**

- mount=target, number 25 refers to the custom character layer. If already riding, a new request is not required.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Complete Function with Bounded Wait - Script Class

**Parameters and execution flow:**

- target — ID targets. One request, then up to 20 waits for 50 ms. true/false returns our helper, UO.Mount itself returns Unit.
- false means that the layer did not appear within this period; a late server response is still possible.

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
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
