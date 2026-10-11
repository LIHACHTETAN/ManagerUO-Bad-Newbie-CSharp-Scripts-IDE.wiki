[Українська](API-UO-CloseClientUIWindow) · [Русский](RU-API-UO-CloseClientUIWindow) · [English](EN-API-UO-CloseClientUIWindow) · [Deutsch](DE-API-UO-CloseClientUIWindow) · [Français](FR-API-UO-CloseClientUIWindow) · [Italiano](IT-API-UO-CloseClientUIWindow) · [Español](ES-API-UO-CloseClientUIWindow) · [繁體中文](ZH-TW-API-UO-CloseClientUIWindow) · [日本語](JA-API-UO-CloseClientUIWindow) · [한국어](KO-API-UO-CloseClientUIWindow)

# UO.CloseClientUIWindow

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

Closes the local client window of the specified type for a specific object. For example, you can remove the character's paper doll, his status, or the backpack window. The command does not close the game client and does not respond to server gump buttons.

## Parameters

- `UIWindowType` — Mandatory numeric window code: 0 — paperdoll (equipment), 1 — character status, 2 — profile, 3 — container. This is a separate list of four codes, not the graphic/type of the body and not the ID server gump. Other numbers do not find the window.
- `ID` — Serial of the object to which the window belongs: self/serial of the character for types 0..2, backpack/serial of the container for type 3. Accepts a number, a hex string, or a resolvable object alias. This is not the window number in the list InfoGumps. An unknown object alias is converted to 0.

## Return value

void - no value. The call is written on a separate line, without var result = and without if UO.CloseClientUIWindow(...). If there is no suitable open window, nothing happens; the command does not return true/false.

## Behavior

- Both parameters are required. Both the window class and LocalSerial are compared. Calling with (3, self) does not mean backpack: the backpack requires backpack.
- The bypass affects open, not yet destroyed windows of this type/serial; all matching windows are closed on the game thread. The remaining windows remain open.
- The interface closes, items are not removed from the container, and the character does not disappear from the world. It's safe to repeat: if the window is already closed, there is no match.
- For server-side dialogs, study [UO.CloseSimpleGump](EN-API-UO-CloseSimpleGump) and [UO.NumGumpButton](EN-API-UO-NumGumpButton); the codes 0..3 of this command do not apply there.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Remove your paper doll - direct script

**Parameters and execution flow:**

- Only the window for your character’s equipment closes; his status, profile and backpack remain separate windows.

```csharp
UO.CloseClientUIWindow(0, "self");
```

### 2. Close the backpack window after working with things - script function

**Parameters and execution flow:**

- If the backpack was not opened, the action will not change anything. This command does not move items and does not return a result.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Remove the status and profile of the selected character - scenario class

**Parameters and execution flow:**

- 1 - status, 2 - profile. id — serial of the selected mobile. ASC(text,0) here parses the string serial into a number with a spare 0. The user procedure does not promise anything about the presence of a window; both calls have Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
