[Українська](API-UO-SetPauseScriptOnDisconnectStatus) · [Русский](RU-API-UO-SetPauseScriptOnDisconnectStatus) · [English](EN-API-UO-SetPauseScriptOnDisconnectStatus) · [Deutsch](DE-API-UO-SetPauseScriptOnDisconnectStatus) · [Français](FR-API-UO-SetPauseScriptOnDisconnectStatus) · [Italiano](IT-API-UO-SetPauseScriptOnDisconnectStatus) · [Español](ES-API-UO-SetPauseScriptOnDisconnectStatus) · [繁體中文](ZH-TW-API-UO-SetPauseScriptOnDisconnectStatus) · [日本語](JA-API-UO-SetPauseScriptOnDisconnectStatus) · [한국어](KO-API-UO-SetPauseScriptOnDisconnectStatus)

# UO.SetPauseScriptOnDisconnectStatus

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetPauseScriptOnDisconnectStatus(object? arg0);
```

Changes the rule for scripts to pause when the connection is lost.

## Parameters

- `Value` - 0 turns off; any non-zero integer includes.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- SetPauseScriptOnDisconnectStatus sets _manager.PauseScriptsOnDisconnect = enabled != 0. Already running scripts do not receive the PauseResumeScript command here.
- Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes the rule for scripts to pause when the connection is lost.

```csharp
UO.SetPauseScriptOnDisconnectStatus(1);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- SetPauseScriptOnDisconnectStatus sets _manager.PauseScriptsOnDisconnect = enabled != 0. Already running scripts do not receive the PauseResumeScript command here.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetPauseScriptOnDisconnectStatus(0);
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
        UO.SetPauseScriptOnDisconnectStatus(mode);
    }
}
```
