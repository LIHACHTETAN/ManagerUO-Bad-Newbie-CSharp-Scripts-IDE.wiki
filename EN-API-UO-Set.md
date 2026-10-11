[Українська](API-UO-Set) · [Русский](RU-API-UO-Set) · [English](EN-API-UO-Set) · [Deutsch](DE-API-UO-Set) · [Français](FR-API-UO-Set) · [Italiano](IT-API-UO-Set) · [Español](ES-API-UO-Set) · [繁體中文](ZH-TW-API-UO-Set) · [日本語](JA-API-UO-Set) · [한국어](KO-API-UO-Set)

# UO.Set

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Set(object? arg0, object? arg1);
```

Changes one of three legacy settings.

## Parameters

- `name` — Case insensitive string: "finddistance", "grabdelay" or "equipfordress". The unknown name is silently ignored.
- `value` — int or double/0x-text. For the string form TryStr2Int; incorrect text becomes 0, not an error.
- `valueStr` — int or double/0x-text. For the string form TryStr2Int; incorrect text becomes 0, not an error.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- finddistance calls bridge.SetFindDistance, grabdelay calls bridge.SetGrabDelay, equipfordress assigns state.UseEquipForDress. These are three separate settings; There is no universal setter for arbitrary properties.
- The string value is first converted TryStr2Int with fallback=0. Therefore, a typo may write 0 into the recognized setting. Set itself does not look for objects and does not change clothes.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes one of three legacy settings.

```csharp
UO.Set("finddistance", 10);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- finddistance calls bridge.SetFindDistance, grabdelay calls bridge.SetGrabDelay, equipfordress assigns state.UseEquipForDress. These are three separate settings; There is no universal setter for arbitrary properties.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The string value is first converted TryStr2Int with fallback=0. Therefore, a typo may write 0 into the recognized setting. Set itself does not look for objects and does not change clothes.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```
