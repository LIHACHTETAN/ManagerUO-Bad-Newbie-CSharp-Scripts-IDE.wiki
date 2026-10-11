[Українська](API-UO-ReceiveObjectName) · [Русский](RU-API-UO-ReceiveObjectName) · [English](EN-API-UO-ReceiveObjectName) · [Deutsch](DE-API-UO-ReceiveObjectName) · [Français](FR-API-UO-ReceiveObjectName) · [Italiano](IT-API-UO-ReceiveObjectName) · [Español](ES-API-UO-ReceiveObjectName) · [繁體中文](ZH-TW-API-UO-ReceiveObjectName) · [日本語](JA-API-UO-ReceiveObjectName) · [한국어](KO-API-UO-ReceiveObjectName)

# UO.ReceiveObjectName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ReceiveObjectName(object? arg0);
void UO.ReceiveObjectName(object? arg0, object? arg1);
```

Requests the name of an object with a single-click request.

## Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `timeout` — Optional int, milliseconds; default is 0. A negative value does not add anticipation.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id) is empty; pause no more than 25 ms. An already well-known name ends the wait immediately.
- Without timeout, only Click is executed. There is no return name: read GetName separately; the end of the wait can mean timeout.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the name of an object with a single-click request.

```csharp
UO.ReceiveObjectName("lasttarget");
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id) is empty; pause no more than 25 ms. An already well-known name ends the wait immediately.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Without timeout, only Click is executed. There is no return name: read GetName separately; the end of the wait can mean timeout.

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
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
