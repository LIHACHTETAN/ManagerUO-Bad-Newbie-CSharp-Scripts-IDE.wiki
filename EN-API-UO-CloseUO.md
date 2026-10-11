[Українська](API-UO-CloseUO) · [Русский](RU-API-UO-CloseUO) · [English](EN-API-UO-CloseUO) · [Deutsch](DE-API-UO-CloseUO) · [Français](FR-API-UO-CloseUO) · [Italiano](IT-API-UO-CloseUO) · [Español](ES-API-UO-CloseUO) · [繁體中文](ZH-TW-API-UO-CloseUO) · [日本語](JA-API-UO-CloseUO) · [한국어](KO-API-UO-CloseUO)

# UO.CloseUO

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.CloseUO();
```

Requests the current client application to exit via Client.Game.Exit.

## Parameters

There are no parameters.

## Return value

void - no return value.

## Behavior

- CloseUO is sent to the same bridge.CloseHandle. Exit is executed on the game thread; if Client.Game is missing, there is no action. The command is not a shutdown of a separate gump.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Terminate Client - Direct Script

**Parameters and execution flow:**

- The call requests termination of the client application.

```csharp
UO.CloseUO();
```

### 2. Explicit termination condition - script function

**Parameters and execution flow:**

- The example shows a controlled condition; the value 0 keeps the client open.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Completion Procedure - Script Class

**Parameters and execution flow:**

- A fully declared helper allows for explicit exit enablement.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
