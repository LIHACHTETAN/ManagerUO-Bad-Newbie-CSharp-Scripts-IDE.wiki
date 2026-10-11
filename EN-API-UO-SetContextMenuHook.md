[Українська](API-UO-SetContextMenuHook) · [Русский](RU-API-UO-SetContextMenuHook) · [English](EN-API-UO-SetContextMenuHook) · [Deutsch](DE-API-UO-SetContextMenuHook) · [Français](FR-API-UO-SetContextMenuHook) · [Italiano](IT-API-UO-SetContextMenuHook) · [Español](ES-API-UO-SetContextMenuHook) · [繁體中文](ZH-TW-API-UO-SetContextMenuHook) · [日本語](JA-API-UO-SetContextMenuHook) · [한국어](KO-API-UO-SetContextMenuHook)

# UO.SetContextMenuHook

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Registers a one-time selection of a context menu item.

## Parameters

- `MenuID` — Serial of the menu object, converted to uint; 0 fits any serial. This is not server gump ID.
- `EntryNumber` — Zero point index; a negative value disables the pending context hook. 0..GetArrayLength(UO.GetContextMenu())-1.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge passes data to _manager.SetContextMenuHook, where _contextMenuSerial/_contextMenuEntry is stored. The ProcessMenuHooks handler waits for an existing matching context menu.
- If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Registers a one-time selection of a context menu item.

```csharp
UO.SetContextMenuHook(0, 0);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge passes data to _manager.SetContextMenuHook, where _contextMenuSerial/_contextMenuEntry is stored. The ProcessMenuHooks handler waits for an existing matching context menu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```
