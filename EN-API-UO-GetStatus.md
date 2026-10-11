[Українська](API-UO-GetStatus) · [Русский](RU-API-UO-GetStatus) · [English](EN-API-UO-GetStatus) · [Deutsch](DE-API-UO-GetStatus) · [Français](FR-API-UO-GetStatus) · [Italiano](IT-API-UO-GetStatus) · [Español](ES-API-UO-GetStatus) · [繁體中文](ZH-TW-API-UO-GetStatus) · [日本語](JA-API-UO-GetStatus) · [한국어](KO-API-UO-GetStatus)

# UO.GetStatus

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.GetStatus(object? arg0);
```

Sends a server request for the status of the specified mobile.

## Parameters

- `id` — Serial of the object or supported name of self/backpack/lasttarget/saved object; numeric strings and 0x strings are resolved by runtime.

## Return value

void - no return value.

## Behavior

- string-form resolves name via GetObject; The int-form renders serial directly. Bridge calls GameActions.RequestMobileStatus(world,serial,true). The command does not return data and does not wait for a response. Read GetHP/GetMaxHP and other getters separately after the world update.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Requesting self status - direct script

**Parameters and execution flow:**

- A status request is sent without waiting for a response.

```csharp
UO.GetStatus("self");
```

### 2. Query by serial — script function

**Parameters and execution flow:**

- The int form sends the same request.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

### 3. Reading after a pause - script class

**Parameters and execution flow:**

- A pause does not guarantee a new answer; getters return the current local model.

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
