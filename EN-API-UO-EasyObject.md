[Українська](API-UO-EasyObject) · [Русский](RU-API-UO-EasyObject) · [English](EN-API-UO-EasyObject) · [Deutsch](DE-API-UO-EasyObject) · [Français](FR-API-UO-EasyObject) · [Italiano](IT-API-UO-EasyObject) · [Español](ES-API-UO-EasyObject) · [繁體中文](ZH-TW-API-UO-EasyObject) · [日本語](JA-API-UO-EasyObject) · [한국어](KO-API-UO-EasyObject)

# UO.EasyObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.EasyObject(object? arg0);
void UO.EasyObject(object? arg0, object? arg1);
```

Stores the object name without an interactive target query.

## Parameters

- `name` — The name of the runtime Objects entry, converted to string.
- `object` — Optional serial/link. Without it, GetLastObject is preserved.

## Return value

void - no return value.

## Behavior

- State.Objects.Set replaces the name entry. The one-argument form uses the last object used rather than LastTarget. The presence of an object in the world is not separately checked by this branch.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Save last object - direct script

**Parameters and execution flow:**

- The name is given to the current LastObject.

```csharp
UO.EasyObject("last-used");
```

### 2. Save yourself - script function

**Parameters and execution flow:**

- The two-argument form saves the passed serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

### 3. Delete Temporary Entry - Script Class

**Parameters and execution flow:**

- Forget deletes only the stored name association.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```
