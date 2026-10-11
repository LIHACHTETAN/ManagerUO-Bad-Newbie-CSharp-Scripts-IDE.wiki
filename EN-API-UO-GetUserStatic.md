[Українська](API-UO-GetUserStatic) · [Русский](RU-API-UO-GetUserStatic) · [English](EN-API-UO-GetUserStatic) · [Deutsch](DE-API-UO-GetUserStatic) · [Français](FR-API-UO-GetUserStatic) · [Italiano](IT-API-UO-GetUserStatic) · [Español](ES-API-UO-GetUserStatic) · [繁體中文](ZH-TW-API-UO-GetUserStatic) · [日本語](JA-API-UO-GetUserStatic) · [한국어](KO-API-UO-GetUserStatic)

# UO.GetUserStatic

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetUserStatic(object? arg0);
```

Reads a saved user static record.

## Parameters

- `id` - int ID received by AddUserStatic; not graphic/type and not serial of the world.

## Return value

string — saved serialized record; unknown ID gives an empty string.

## Behavior

- state.UserStatics.TryGetValue returns the string without parsing it. Geometric notation - "graphic|x|y|z|hue|map"; old text entries may be different text.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads a saved user static record.

```csharp
UO.Print(UO.GetUserStatic(1));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- state.UserStatics.TryGetValue returns the string without parsing it. Geometric notation - "graphic|x|y|z|hue|map"; old text entries may be different text.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
