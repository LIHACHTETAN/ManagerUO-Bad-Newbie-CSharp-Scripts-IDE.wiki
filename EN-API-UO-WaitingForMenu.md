[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.WaitingForMenu(object? delay);
int UO.WaitingForMenu(object? delay, object? menuCount);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu, object? menuName);
int UO.WaitingForMenu(object? delayValue, object? menuCountValue, object? blockMenuValue, object? menuNameValue, object? skillOrSerial);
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
- The count is checked when a new menu identity appears. The native engine receives a signal when the menu changes. A successful match closes the menu if blockMenu is nonzero. The full caption is matched case-sensitively.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.WaitingForMenu(3000);
UO.Print("WaitingForMenu: " + Convert.ToString(result));
```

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
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The count is checked when a new menu identity appears. The native engine receives a signal when the menu changes. A successful match closes the menu if blockMenu is nonzero. The full caption is matched case-sensitively.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

### `UO.WaitingForMenu(delay)` — `UO.WaitingForMenu(Any)`

**Parameters:** `delay` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-C#helper-c266c0e309441c25).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay) => WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

### `UO.WaitingForMenu(delay, menuCount)` — `UO.WaitingForMenu(Any,Any)`

**Parameters:** `delay` (Any), `menuCount` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-1#helper-1d8ff5e268bceb82).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount) => WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

### `UO.WaitingForMenu(delay, menuCount, blockMenu)` — `UO.WaitingForMenu(Any,Any,Any)`

**Parameters:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-4#helper-4e33d14c3de6e531).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```

### `UO.WaitingForMenu(delay, menuCount, blockMenu, menuName)` — `UO.WaitingForMenu(Any,Any,Any,Any)`

**Parameters:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any), `menuName` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-1#helper-16bd62baa91c74d2).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName) => WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero);
```

### `UO.WaitingForMenu(delayValue, menuCountValue, blockMenuValue, menuNameValue, skillOrSerial)` — `UO.WaitingForMenu(Any,Any,Any,Any,Any)`

**Parameters:** `delayValue` (Any), `menuCountValue` (Any), `blockMenuValue` (Any), `menuNameValue` (Any), `skillOrSerial` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#helper-60bebe6b17e89fb4).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(delayValue)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `menuNameValue.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](EN-Runtime-Helpers-4#helper-4b34b4cd7f79f627): `TriggerWaitAction(skillOrSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`](EN-Runtime-Helpers-B#helper-b1dc7714eb69ca02): `bridge.GetLastMenuIdentity()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`](EN-Runtime-Helpers-D#helper-de73435894a0a88c): `bridge.GetLastMenuCaption()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](EN-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(Math.Min(25, Math.Max(1, delay)))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)

        {

            int delay = Math.Max(0, NumberConversions.ToInt(delayValue));

            int requiredMenuCount = Math.Max(1, NumberConversions.ToInt(menuCountValue));

            bool blockMenu = NumberConversions.ToInt(blockMenuValue) != 0;

            string expectedName = menuNameValue.ToString() ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(delay);

            string previousIdentity = string.Empty;

            int observedMenuCount = 0;



            TriggerWaitAction(skillOrSerial);



            do

            {

                string identity = bridge.GetLastMenuIdentity() ?? string.Empty;

                if (identity.Length == 0)

                {

                    // Reset between server menus so an identical menu opened again

                    // still counts as a new appearance.

                    previousIdentity = string.Empty;

                }

                else if (!identity.Equals(previousIdentity, StringComparison.Ordinal))

                {

                    previousIdentity = identity;

                    observedMenuCount++;

                    string caption = bridge.GetLastMenuCaption() ?? string.Empty;

                    bool nameMatches = expectedName.Length == 0

                        || caption.Equals(expectedName, StringComparison.Ordinal);

                    if (observedMenuCount >= requiredMenuCount && nameMatches)

                    {

                        if (blockMenu)

                            bridge.CloseMenu();

                        return 1;

                    }

                }



                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, delay)));

            }

            while (true);



            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
