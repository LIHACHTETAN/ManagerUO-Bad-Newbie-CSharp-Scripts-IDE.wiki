[Українська](API-UO-OpenContainer) · [Русский](RU-API-UO-OpenContainer) · [English](EN-API-UO-OpenContainer) · [Deutsch](DE-API-UO-OpenContainer) · [Français](FR-API-UO-OpenContainer) · [Italiano](IT-API-UO-OpenContainer) · [Español](ES-API-UO-OpenContainer) · [繁體中文](ZH-TW-API-UO-OpenContainer) · [日本語](JA-API-UO-OpenContainer) · [한국어](KO-API-UO-OpenContainer)

# UO.OpenContainer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.OpenContainer(object? arg0);
void UO.OpenContainer(object? arg0, object? arg1);
```

Requests to open a container.

## Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `timeout` — Optional int, milliseconds; default is 0. A negative value does not add anticipation.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.OpenContainer calls UseObject(id), then UO.Wait(timeout) only if timeout>0. The pause is fixed; the presence/contents of the container are not checked.
- Without timeout there is no pause. The end of the pause should not be taken as evidence that the content has opened or fully loaded.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests to open a container.

```csharp
UO.OpenContainer("lasttarget");
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.OpenContainer calls UseObject(id), then UO.Wait(timeout) only if timeout>0. The pause is fixed; the presence/contents of the container are not checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.OpenContainer("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Without timeout there is no pause. The end of the pause should not be taken as evidence that the content has opened or fully loaded.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.OpenContainer(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
