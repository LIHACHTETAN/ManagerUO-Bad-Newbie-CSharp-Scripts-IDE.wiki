[Українська](API-UO-GameServerIPString) · [Русский](RU-API-UO-GameServerIPString) · [English](EN-API-UO-GameServerIPString) · [Deutsch](DE-API-UO-GameServerIPString) · [Français](FR-API-UO-GameServerIPString) · [Italiano](IT-API-UO-GameServerIPString) · [Español](ES-API-UO-GameServerIPString) · [繁體中文](ZH-TW-API-UO-GameServerIPString) · [日本語](JA-API-UO-GameServerIPString) · [한국어](KO-API-UO-GameServerIPString)

# UO.GameServerIPString

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GameServerIPString();
```

Reads the configured server address from the client's global settings.

## Parameters

There are no parameters.

## Return value

string — Settings.GlobalSettings.IP or an empty string if there is no value.

## Behavior

- GameServerAddress in the current bridge reads the global setting IP. This is not a DNS/network request, nor is it checking the actual peer's address; a manager session can have its own connection parameters.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read address - direct script

**Parameters and execution flow:**

- The current global setting IP is returned.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

### 2. Check for empty address - script function

**Parameters and execution flow:**

- A blank value indicates no configuration and not a measured network failure.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Save Snapshot - Script Class

**Parameters and execution flow:**

- The variable stores the string obtained by the first call.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
