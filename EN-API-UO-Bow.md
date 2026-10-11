[Українська](API-UO-Bow) · [Русский](RU-API-UO-Bow) · [English](EN-API-UO-Bow) · [Deutsch](DE-API-UO-Bow) · [Français](FR-API-UO-Bow) · [Italiano](IT-API-UO-Bow) · [Español](ES-API-UO-Bow) · [繁體中文](ZH-TW-API-UO-Bow) · [日本語](JA-API-UO-Bow) · [한국어](KO-API-UO-Bow)

# UO.Bow

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Bow();
```

Sends the bow character's action via GameActions.EmoteAction.

## Parameters

There are no parameters.

## Return value

void - no return value.

## Behavior

- This is the character's animation/action. The command does not return a server confirmation and does not wait for the animation to finish.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Bow - direct script

**Parameters and execution flow:**

- Send one bow.

```csharp
UO.Bow();
```

### 2. Bow when connecting - script function

**Parameters and execution flow:**

- Checking the connection precedes sending the action.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Hello Procedure - Script Class

**Parameters and execution flow:**

- The fully declared procedure dispatches the same action.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```
