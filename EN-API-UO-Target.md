[Українська](API-UO-Target) · [Русский](RU-API-UO-Target) · [English](EN-API-UO-Target) · [Deutsch](DE-API-UO-Target) · [Français](FR-API-UO-Target) · [Italiano](IT-API-UO-Target) · [Español](ES-API-UO-Target) · [繁體中文](ZH-TW-API-UO-Target) · [日本語](JA-API-UO-Target) · [한국어](KO-API-UO-Target)

# UO.Target

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Cancels/sets the expected target or sends an explicit target packet.

## Parameters

- `object` — One argument: serial/alias is put through WaitTargetObject. Without arguments - CancelTarget.
- `targetKey` — In the 2/7 forms of the int arguments of the ID target query, usually UO.TargetID(). It is passed directly into the package and is not keypress.
- `target` — Form 2: serial/alias or "lasttile". Form 7: serial object; "ground" leaves serial=0.
- `targetType` - 7 form only: protocol type target, usually 0 object, 1 tile. Reduced to byte.
- `type` - Only shape 7: graphic and world coordinates for tile/unknown object; graphic/X/Y are converted to ushort, Z to sbyte. For a known entity bridge, replaces them with the actual entity fields.
- `x` - Only shape 7: graphic and world coordinates for tile/unknown object; graphic/X/Y are converted to ushort, Z to sbyte. For a known entity bridge, replaces them with the actual entity fields.
- `y` - Only shape 7: graphic and world coordinates for tile/unknown object; graphic/X/Y are converted to ushort, Z to sbyte. For a known entity bridge, replaces them with the actual entity fields.
- `z` - Only shape 7: graphic and world coordinates for tile/unknown object; graphic/X/Y are converted to ushort, Z to sbyte. For a known entity bridge, replaces them with the actual entity fields.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Forms with no/one arguments go along ExecuteLegacyManualAlias and control the queue. Forms 2/7 call Target directly and send Send_TargetObject, not the next target's queue.
- In the form 2 "lasttile" takes the graphic/X/Y/Z of the saved tile target; its absence displays a message. An unknown object alias also displays a message. The form 7 with targetType=0 attempts to resolve serial; other types leave serial=0.
- Bridge.Target does not check active cursor/match targetKey; pass the current ID. Do not use the old key from the previous request. The call does not wait to be accepted by the server.
- Explicit forms of the 2/7 arguments send the packet directly: negative serial becomes 0, targetKey is cast to uint; this branch does not clear the local cursor/queue or update TicksTarget. TargetToObject/TargetToTile use a different path for the client's active sight.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Cancels/sets the expected target or sends an explicit target packet.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Forms with no/one arguments go along ExecuteLegacyManualAlias and control the queue. Forms 2/7 call Target directly and send Send_TargetObject, not the next target's queue.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge.Target does not check active cursor/match targetKey; pass the current ID. Do not use the old key from the previous request. The call does not wait to be accepted by the server.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
