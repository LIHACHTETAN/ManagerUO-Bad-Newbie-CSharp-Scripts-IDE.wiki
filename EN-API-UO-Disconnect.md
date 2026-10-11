[Українська](API-UO-Disconnect) · [Русский](RU-API-UO-Disconnect) · [English](EN-API-UO-Disconnect) · [Deutsch](DE-API-UO-Disconnect) · [Français](FR-API-UO-Disconnect) · [Italiano](IT-API-UO-Disconnect) · [Español](ES-API-UO-Disconnect) · [繁體中文](ZH-TW-API-UO-Disconnect) · [日本語](JA-API-UO-Disconnect) · [한국어](KO-API-UO-Disconnect)

# UO.Disconnect

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Disconnect();
```

Disconnects the current or installed client transport and prepares scripts for reconnection.

## Parameters

There are no parameters.

## Return value

void - no return value.

## Behavior

- If automatic reconnect is turned off, BeginScriptControlledDisconnect saves the worker making the call for later UO.Connect. The manager session receives RequestDisconnect.
- The standalone client calls Socket.Disconnect and PrepareForReconnect. When global reconnect is enabled, it explicitly schedules the saved scene transition. In LoginScene clears the popup and returns Main.
- Returning void does not report the result of the reconnection. The connection status is read separately; Auto reconnect settings can initiate a new login.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Disconnect session - direct script

**Parameters and execution flow:**

- The command cancels both the active and the installed transport.

```csharp
UO.Disconnect();
```

### 2. Explicit reconnection - script function

**Parameters and execution flow:**

- With AR turned off, the calling worker can reach Connect himself.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Disable connected session only - script class

**Parameters and execution flow:**

- The condition uses a local flag for the current session.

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
