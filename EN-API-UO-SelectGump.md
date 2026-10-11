[Українська](API-UO-SelectGump) · [Русский](RU-API-UO-SelectGump) · [English](EN-API-UO-SelectGump) · [Deutsch](DE-API-UO-SelectGump) · [Français](FR-API-UO-SelectGump) · [Italiano](IT-API-UO-SelectGump) · [Español](ES-API-UO-SelectGump) · [繁體中文](ZH-TW-API-UO-SelectGump) · [日本語](JA-API-UO-SelectGump) · [한국어](KO-API-UO-SelectGump)

# UO.SelectGump

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SelectGump(object? arg0);
```

Selects an existing server gump for subsequent calls.

## Parameters

- `id` - int: Matches LocalSerial or ServerSerial first, then index zero in the current gumps list. These are not ID buttons.
- `gumpId` - int: Matches LocalSerial or ServerSerial first, then index zero in the current gumps list. These are not ID buttons.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.
- Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; to select stable, use the current serial/id.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Selects an existing server gump for subsequent calls.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; to select stable, use the current serial/id.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
