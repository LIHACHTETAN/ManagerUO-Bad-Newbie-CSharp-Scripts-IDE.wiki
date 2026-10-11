[Українська](API-UO-WaitMenu) · [Русский](RU-API-UO-WaitMenu) · [English](EN-API-UO-WaitMenu) · [Deutsch](DE-API-UO-WaitMenu) · [Français](FR-API-UO-WaitMenu) · [Italiano](IT-API-UO-WaitMenu) · [Español](ES-API-UO-WaitMenu) · [繁體中文](ZH-TW-API-UO-WaitMenu) · [日本語](JA-API-UO-WaitMenu) · [한국어](KO-API-UO-WaitMenu)

# UO.WaitMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Registers up to three one-time menu hooks.

## Parameters

- `prompt` — Server menu title template string. Pairs are passed in order header, element.
- `MenuCaption` — Server menu title template string. Pairs are passed in order header, element.
- `prompt1` — Server menu title template string. Pairs are passed in order header, element.
- `prompt2` — Server menu title template string. Pairs are passed in order header, element.
- `prompt3` — Server menu title template string. Pairs are passed in order header, element.
- `choice` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `ElementCaption` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `choice1` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `choice2` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `choice3` — Line for selecting an element for the corresponding header. Not the ID regular gump button.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Each pair is passed to _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes a one-time hook; AutoMenu/two-argument VendorMenu use a constant hook.
- Does not block the script until the menu appears. Hook is consumed by the manager when the menu is suitable; the result of execution by the server is not returned. For a menu use WaitingMenu, for hooks - MenuHookPresent.
- For menu/choice forms, the manager selects the first menu whose title contains prompt, case insensitive; SessionMenu selects the first item whose name contains choice, also case insensitive. Blank text is suitable for anyone; numeric text is a fragment of the name, not an index. A successful selection sends a response and closes the local menu. A one-time hook is deleted only after a successful selection; a permanent hook remains.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Registers up to three one-time menu hooks.

```csharp
UO.WaitMenu("Craft", "Tools");
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Each pair is passed to _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes a one-time hook; AutoMenu/two-argument VendorMenu use a constant hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not block the script until the menu appears. Hook is consumed by the manager when the menu is suitable; the result of execution by the server is not returned. For a menu use WaitingMenu, for hooks - MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```
