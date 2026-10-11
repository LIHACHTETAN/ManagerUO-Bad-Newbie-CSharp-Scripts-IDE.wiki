[Українська](API-UO-ShutdownWindows) · [Русский](RU-API-UO-ShutdownWindows) · [English](EN-API-UO-ShutdownWindows) · [Deutsch](DE-API-UO-ShutdownWindows) · [Français](FR-API-UO-ShutdownWindows) · [Italiano](IT-API-UO-ShutdownWindows) · [Español](ES-API-UO-ShutdownWindows) · [繁體中文](ZH-TW-API-UO-ShutdownWindows) · [日本語](JA-API-UO-ShutdownWindows) · [한국어](KO-API-UO-ShutdownWindows)

# UO.ShutdownWindows

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ShutdownWindows(object? arg0);
```

Always rejects an attempt to shutdown Windows from a script.

## Parameters

- `state` - Legacy argument is stored in the signature, but is not used: any call is blocked.

## Return value

There is no normal result: NativeSubrutineException with the message "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## Behavior

- ExecuteLegacyManualAlias throws an exception immediately. No shutdown, reboot, or launch of an external process is performed.
- All three examples deliberately show forbidden calls and fail when run. They cannot be used as a condition for successful shutdown.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Always rejects an attempt to shutdown Windows from a script.

```csharp
UO.ShutdownWindows(0);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias throws an exception immediately. No shutdown, reboot, or launch of an external process is performed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ShutdownWindows(1);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- All three examples deliberately show forbidden calls and fail when run. They cannot be used as a condition for successful shutdown.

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```
