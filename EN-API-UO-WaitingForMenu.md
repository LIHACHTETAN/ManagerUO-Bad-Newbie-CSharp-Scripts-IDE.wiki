[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

The required number of server menu appearances is limited.

## Parameters

- `delay` — int timeout in milliseconds, negative becomes 0. Even with 0 one check is performed.
- `delayValue` — int timeout in milliseconds, negative becomes 0. Even with 0 one check is performed.
- `menuCount` — Optional number of appearances, minimum 1; default is 1. This is not the number of menu items.
- `menuCountValue` — Optional number of appearances, minimum 1; default is 1. This is not the number of menu items.
- `blockMenu` — An optional non-zero number closes the menu when the condition is met; 0 leaves him.
- `blockMenuValue` — An optional non-zero number closes the menu when the condition is met; 0 leaves him.
- `menuName` - Optional exact title, case sensitive; empty allows anyone.
- `menuNameValue` - Optional exact title, case sensitive; empty allows anyone.
- `skillOrSerial` - Optional last argument: TriggerWaitAction can first use a skill by name or an object by serial. By default 0 - no action.

## Return value

Numeric flag int: 1 - at least menuCount different occurrences are noticed and the last one has the desired title; 0 - timeout. The existing menu can be counted immediately.

## Behavior

- After TriggerWaitAction reads GetLastMenuIdentity; the new identity increases the counter. An empty identity resets the memory of the previous one, so the same menu can be counted again after closing/reopening.
- The count boundary is checked only with a new identity. If and matches, blockMenu closes the menu. Between checks UO.Wait until 25 ms; the header is checked by Ordinal, not substring.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- The required number of server menu appearances is limited.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- After TriggerWaitAction reads GetLastMenuIdentity; the new identity increases the counter. An empty identity resets the memory of the previous one, so the same menu can be counted again after closing/reopening.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The count boundary is checked only with a new identity. If and matches, blockMenu closes the menu. Between checks UO.Wait until 25 ms; the header is checked by Ordinal, not substring.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
