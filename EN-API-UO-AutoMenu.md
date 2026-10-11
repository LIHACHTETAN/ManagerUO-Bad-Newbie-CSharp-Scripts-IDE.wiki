[Українська](API-UO-AutoMenu) · [Русский](RU-API-UO-AutoMenu) · [English](EN-API-UO-AutoMenu) · [Deutsch](DE-API-UO-AutoMenu) · [Français](FR-API-UO-AutoMenu) · [Italiano](IT-API-UO-AutoMenu) · [Español](ES-API-UO-AutoMenu) · [繁體中文](ZH-TW-API-UO-AutoMenu) · [日本語](JA-API-UO-AutoMenu) · [한국어](KO-API-UO-AutoMenu)

# UO.AutoMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Registers a persistent menu hook: when a server menu with a suitable caption appears, the client selects the appropriate item. The call does not open the menu and does not wait for it synchronously.

## Parameters

- `prompt` — substring of the server menu title.
- `choice` — substring of the menu item signature.

## Return value

`void`. The call only registers a hook and does not report whether the menu was found or whether the item was successfully selected.

## Behavior

- Each time the client is updated, the hook looks for a server menu that has not yet been closed and whose title contains `prompt`. If an item is found whose signature contains `choice`, the client selects it. The hook remains registered after selection, so it will work on subsequent matching menus. You can remove hooks using `UO.CancelMenu()`.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Wait for a menu with the title "Choose material" and select the item with the text "Copper". - direct script

**Parameters and execution flow:**

- Wait for a menu with the title "Choose material" and select the item with the text "Copper".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

### 2. Substrings are compared case-insensitively; hook also affects subsequent matched menus. - script function

**Parameters and execution flow:**

- Substrings are compared case-insensitively; hook also affects subsequent matched menus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

### 3. Register a hook for the duration of this task, then delete all hooks for this client. - script class

**Parameters and execution flow:**

- Register a hook for the duration of this task, then delete all hooks for this client.
- Other script actions can be performed before the menu appears.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```
