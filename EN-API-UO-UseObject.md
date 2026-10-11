[Українська](API-UO-UseObject) · [Русский](RU-API-UO-UseObject) · [English](EN-API-UO-UseObject) · [Deutsch](DE-API-UO-UseObject) · [Français](FR-API-UO-UseObject) · [Italiano](IT-API-UO-UseObject) · [Español](ES-API-UO-UseObject) · [繁體中文](ZH-TW-API-UO-UseObject) · [日本語](JA-API-UO-UseObject) · [한국어](KO-API-UO-UseObject)

# UO.UseObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.UseObject(object? arg0);
```

Requests the use of an object by serial. Bridge calls GameActions.DoubleClick; The item is not searched by type.

## Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- GetObject allows alias; unknown name gives -1. After the call, runtime updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.
- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the use of an object by serial. Bridge calls GameActions.DoubleClick; The item is not searched by type.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- GetObject allows alias; unknown name gives -1. After the call, runtime updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
