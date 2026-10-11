[Українська](API-UO-OpenDoor) · [Русский](RU-API-UO-OpenDoor) · [English](EN-API-UO-OpenDoor) · [Deutsch](DE-API-UO-OpenDoor) · [Français](FR-API-UO-OpenDoor) · [Italiano](IT-API-UO-OpenDoor) · [Español](ES-API-UO-OpenDoor) · [繁體中文](ZH-TW-API-UO-OpenDoor) · [日本語](JA-API-UO-OpenDoor) · [한국어](KO-API-UO-OpenDoor)

# UO.OpenDoor

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.OpenDoor();
```

Requests the door to be opened for the character.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- OpenDoor calls GameActions.OpenDoor via Invoke. Serial door is not accepted; the search and discovery rules belong to GameActions/server.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the door to be opened for the character.

```csharp
UO.OpenDoor();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- OpenDoor calls GameActions.OpenDoor via Invoke. Serial door is not accepted; the search and discovery rules belong to GameActions/server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```
