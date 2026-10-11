[Українська](API-UO-UserStaticExists) · [Русский](RU-API-UO-UserStaticExists) · [English](EN-API-UO-UserStaticExists) · [Deutsch](DE-API-UO-UserStaticExists) · [Français](FR-API-UO-UserStaticExists) · [Italiano](IT-API-UO-UserStaticExists) · [Español](ES-API-UO-UserStaticExists) · [繁體中文](ZH-TW-API-UO-UserStaticExists) · [日本語](JA-API-UO-UserStaticExists) · [한국어](KO-API-UO-UserStaticExists)

# UO.UserStaticExists

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.UserStaticExists(object? arg0);
```

Checks for the presence of ID in user static records.

## Parameters

- `id` - int ID AddUserStatic; not graphic/type and not serial.

## Return value

Numerical flag int: 1 - the key is in the state. UserStatics, 0 - absent.

## Behavior

- Only ContainsKey is checked in the runtime dictionary. The visibility of an object on the map, the successful creation of a bridge object, and the server world are not checked.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Checks for the presence of ID in user static records.

```csharp
UO.Print(UO.UserStaticExists(1));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Only ContainsKey is checked in the runtime dictionary. The visibility of an object on the map, the successful creation of a bridge object, and the server world are not checked.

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
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
