[Українська](API-UO-ReqVirtuesGump) · [Русский](RU-API-UO-ReqVirtuesGump) · [English](EN-API-UO-ReqVirtuesGump) · [Deutsch](DE-API-UO-ReqVirtuesGump) · [Français](FR-API-UO-ReqVirtuesGump) · [Italiano](IT-API-UO-ReqVirtuesGump) · [Español](ES-API-UO-ReqVirtuesGump) · [繁體中文](ZH-TW-API-UO-ReqVirtuesGump) · [日本語](JA-API-UO-ReqVirtuesGump) · [한국어](KO-API-UO-ReqVirtuesGump)

# UO.ReqVirtuesGump

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ReqVirtuesGump();
```

Requests a character's virtues window.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- RequestVirtuesGump, if there is a Player, calls ReplyGump with gumpID=0x1CD, button=1 and serial character. Without Player there is no request.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests a character's virtues window.

```csharp
UO.ReqVirtuesGump();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- RequestVirtuesGump, if there is a Player, calls ReplyGump with gumpID=0x1CD, button=1 and serial character. Without Player there is no request.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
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
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```
