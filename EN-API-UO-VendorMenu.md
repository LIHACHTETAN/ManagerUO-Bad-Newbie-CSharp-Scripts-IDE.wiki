[Українська](API-UO-VendorMenu) · [Русский](RU-API-UO-VendorMenu) · [English](EN-API-UO-VendorMenu) · [Deutsch](DE-API-UO-VendorMenu) · [Français](FR-API-UO-VendorMenu) · [Italiano](IT-API-UO-VendorMenu) · [Español](ES-API-UO-VendorMenu) · [繁體中文](ZH-TW-API-UO-VendorMenu) · [日本語](JA-API-UO-VendorMenu) · [한국어](KO-API-UO-VendorMenu)

# UO.VendorMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.VendorMenu(object? arg0);
void UO.VendorMenu(object? arg0, object? arg1);
```

Uses a seller or registers a permanent menu hook.

## Parameters

- `vendor` — Form with one argument: serial/alias of the seller object.
- `menu` — A form with two arguments: a title and a menu element, both as text. This is a different operation; the first argument is not serial.
- `choice` — A form with two arguments: a title and a menu element, both as text. This is a different operation; the first argument is not serial.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- One argument calls bridge.UseObject. The two arguments call bridge.AddMenuHook(menu,choice,true), where true means a repeatable hook.
- Does not automatically buy or sell. Opening and selecting menus is determined by the server; the registered hook acts on the next matching menus until canceled.
- For menu/choice forms, the manager selects the first menu whose title contains prompt, case insensitive; SessionMenu selects the first item whose name contains choice, also case insensitive. Blank text is suitable for anyone; numeric text is a fragment of the name, not an index. A successful selection sends a response and closes the local menu. A one-time hook is deleted only after a successful selection; a permanent hook remains.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Uses a seller or registers a permanent menu hook.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- One argument calls bridge.UseObject. The two arguments call bridge.AddMenuHook(menu,choice,true), where true means a repeatable hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not automatically buy or sell. Opening and selecting menus is determined by the server; the registered hook acts on the next matching menus until canceled.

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
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```
