[Українська](API-UO-SetGump) · [Русский](RU-API-UO-SetGump) · [English](EN-API-UO-SetGump) · [Deutsch](DE-API-UO-SetGump) · [Français](FR-API-UO-SetGump) · [Italiano](IT-API-UO-SetGump) · [Español](ES-API-UO-SetGump) · [繁體中文](ZH-TW-API-UO-SetGump) · [日本語](JA-API-UO-SetGump) · [한국어](KO-API-UO-SetGump)

# UO.SetGump

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

Changes the field of an existing server gump.

## Parameters

- `gumpId` - Only form with four arguments: serial/id or zero gump index. The form with three uses -1—the selected/last gump.
- `identifier` — String "checkbox", "radio" or "textentry", case is not important. An unsupported name does not change the field.
- `key` - int: first LocalSerial/ID element, then zero index among elements of the specified kind. No element - error message.
- `stateValue` — For checkbox/radio: "checked", "true" case insensitive or non-zero recognized int includes; the other turns off. For textentry - all text through ToString.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- SetGumpValue calls TrySetGumpValue; with 0 displays a message. Changes the local field of an already existing gump and does not register a hook waiting for a new window.
- Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes the field of an existing server gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- SetGumpValue calls TrySetGumpValue; with 0 displays a message. Changes the local field of an already existing gump and does not register a hook waiting for a new window.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.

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
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
