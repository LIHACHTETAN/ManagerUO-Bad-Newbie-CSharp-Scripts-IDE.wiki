[Українська](API-UO-SetARStatus) · [Русский](RU-API-UO-SetARStatus) · [English](EN-API-UO-SetARStatus) · [Deutsch](DE-API-UO-SetARStatus) · [Français](FR-API-UO-SetARStatus) · [Italiano](IT-API-UO-SetARStatus) · [Español](ES-API-UO-SetARStatus) · [繁體中文](ZH-TW-API-UO-SetARStatus) · [日本語](JA-API-UO-SetARStatus) · [한국어](KO-API-UO-SetARStatus)

# UO.SetARStatus

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetARStatus(object? arg0);
```

Enables or disables automatic reconnection.

## Parameters

- `Value` - 0 turns off; any non-zero integer includes.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.SetAutoReconnect changes the automatic reconnection setting. The value is interpreted as enabled != 0; There is no immediate login/logout to the server.
- Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Enables or disables automatic reconnection.

```csharp
UO.SetARStatus(1);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.SetAutoReconnect changes the automatic reconnection setting. The value is interpreted as enabled != 0; There is no immediate login/logout to the server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetARStatus(0);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```
