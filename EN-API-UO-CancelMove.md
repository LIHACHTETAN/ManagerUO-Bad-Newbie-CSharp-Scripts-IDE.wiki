[Українська](API-UO-CancelMove) · [Русский](RU-API-UO-CancelMove) · [English](EN-API-UO-CancelMove) · [Deutsch](DE-API-UO-CancelMove) · [Français](FR-API-UO-CancelMove) · [Italiano](IT-API-UO-CancelMove) · [Español](ES-API-UO-CancelMove) · [繁體中文](ZH-TW-API-UO-CancelMove) · [日本語](JA-API-UO-CancelMove) · [한국어](KO-API-UO-CancelMove)

# UO.CancelMove

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.CancelMove();
```

Disables allowing further movement by the script via MoveOff.

## Parameters

There are no parameters.

## Return value

void - no return value.

## Behavior

- Calls MoveOff, which puts the runtime/manager in the MoveEnabled=false state. To enable movement again, MoveOn is needed. The command does not roll back steps that have already been sent.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Deny movement - direct script

**Parameters and execution flow:**

- The following motion commands respect the resolution being turned off.

```csharp
UO.CancelMove();
```

### 2. Allow movement again - script function

**Parameters and execution flow:**

- MoveOn explicitly restores resolution.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

### 3. Protective Stop on No Connection - Script Class

**Parameters and execution flow:**

- A disconnected connection is used as a condition to prohibit subsequent steps.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
