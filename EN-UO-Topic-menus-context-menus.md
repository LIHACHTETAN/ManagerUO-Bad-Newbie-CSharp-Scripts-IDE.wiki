[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Menus & Context Menus

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Old menus, context menus and text input. These are separate mechanisms; take the item number from the answer of the desired menu.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| AutoMenu | [UO.AutoMenu](EN-UO-Topic-menus-context-menus#uoautomenu) |
| WaitMenu | [UO.WaitMenu](EN-UO-Topic-menus-context-menus#uowaitmenu-1) |
| Menu Hooks | [UO.MenuHookPresent](EN-UO-Topic-menus-context-menus#uomenuhookpresent) · [UO.CancelAllMenuHooks](EN-UO-Topic-menus-context-menus#uocancelallmenuhooks) |
| Menu Items | [UO.GetMenuItems](EN-UO-Topic-menus-context-menus#uogetmenuitems) · [UO.GetMenuItemsEx](EN-UO-Topic-menus-context-menus#uogetmenuitemsex) · [UO.GetLastMenuItems](EN-UO-Topic-menus-context-menus#uogetlastmenuitems) |
| CancelMenu | [UO.CancelMenu](EN-UO-Topic-menus-context-menus#uocancelmenu) |
| Context Menu | [UO.GetContextMenu](EN-UO-Topic-menus-context-menus#uogetcontextmenu) · [UO.ClearContextMenu](EN-UO-Topic-menus-context-menus#uoclearcontextmenu) |
| RequestContextMenu | [UO.RequestContextMenu](EN-UO-Topic-menus-context-menus#uorequestcontextmenu-1) |
| Context Menu Hooks | [UO.SetContextMenuHook](EN-UO-Topic-menus-context-menus#uosetcontextmenuhook) |

<a id="все-команды-темы"></a>
## All theme commands

### Menus

[UO.AutoMenu](EN-UO-Topic-menus-context-menus#uoautomenu) · [UO.WaitMenu](EN-UO-Topic-menus-context-menus#uowaitmenu-1) · [UO.GetMenuItems](EN-UO-Topic-menus-context-menus#uogetmenuitems) · [UO.GetMenuItemsEx](EN-UO-Topic-menus-context-menus#uogetmenuitemsex) · [UO.GetLastMenuItems](EN-UO-Topic-menus-context-menus#uogetlastmenuitems) · [UO.MenuHookPresent](EN-UO-Topic-menus-context-menus#uomenuhookpresent) · [UO.MenuPresent](EN-UO-Topic-menus-context-menus#uomenupresent) · [UO.CancelAllMenuHooks](EN-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [UO.CancelMenu](EN-UO-Topic-menus-context-menus#uocancelmenu) · [UO.CloseMenu](EN-UO-Topic-menus-context-menus#uoclosemenu) · [UO.WaitingForMenu](EN-UO-Topic-menus-context-menus#uowaitingformenu) · [UO.WaitingMenu](EN-UO-Topic-menus-context-menus#uowaitingmenu)

### Context Menu

[UO.GetContextMenu](EN-UO-Topic-menus-context-menus#uogetcontextmenu) · [UO.RequestContextMenu](EN-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [UO.SetContextMenuHook](EN-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [UO.ClearContextMenu](EN-UO-Topic-menus-context-menus#uoclearcontextmenu)

### Text Entry

[UO.WaitTextEntry](EN-UO-Topic-menus-context-menus#uowaittextentry) · [UO.ConsoleEntryReply](EN-UO-Topic-menus-context-menus#uoconsoleentryreply) · [UO.ConsoleEntryUnicodeReply](EN-UO-Topic-menus-context-menus#uoconsoleentryunicodereply)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.RequestContextMenu

[Parameters, result and all scenarios](EN-UO-Topic-menus-context-menus#uorequestcontextmenu-1)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Parameters, result and all scenarios](EN-UO-Topic-menus-context-menus#uowaitmenu-1)

```csharp
UO.WaitMenu("Craft", "Tools");
```

## Complete command reference

---

<a name="uo-automenu"></a>
## UO.AutoMenu

[Українська](UO-Topic-menus-context-menus#uoautomenu) · [Русский](RU-UO-Topic-menus-context-menus#uoautomenu) · [English](EN-UO-Topic-menus-context-menus#uoautomenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uoautomenu) · [Français](FR-UO-Topic-menus-context-menus#uoautomenu) · [Italiano](IT-UO-Topic-menus-context-menus#uoautomenu) · [Español](ES-UO-Topic-menus-context-menus#uoautomenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoautomenu) · [日本語](JA-UO-Topic-menus-context-menus#uoautomenu) · [한국어](KO-UO-Topic-menus-context-menus#uoautomenu)

<a name="uo-automenu-c-signatures"></a>
### C# signatures

```csharp
void UO.AutoMenu(object? prompt, object? choice);
```

Registers a persistent menu hook: when a server menu with a suitable caption appears, the client selects the appropriate item. The call does not open the menu and does not wait for it synchronously.

<a name="uo-automenu-parameters"></a>
### Parameters

- `prompt` — substring of the server menu title.
- `choice` — substring of the menu item signature.

<a name="uo-automenu-return-value"></a>
### Return value

`void`. The call only registers a hook and does not report whether the menu was found or whether the item was successfully selected.

<a name="uo-automenu-behavior"></a>
### Behavior

- Each time the client is updated, the hook looks for a server menu that has not yet been closed and whose title contains `prompt`. If an item is found whose signature contains `choice`, the client selects it. The hook remains registered after selection, so it will work on subsequent matching menus. You can remove hooks using `UO.CancelMenu()`.

<a name="uo-automenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-automenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-1-wait-for-a-menu-with-the-title-choose-material-and-select-the-item-with-the-text-copper---direct-script"></a>
#### 1. Wait for a menu with the title "Choose material" and select the item with the text "Copper". - direct script

**Parameters and execution flow:**

- Wait for a menu with the title "Choose material" and select the item with the text "Copper".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-2-substrings-are-compared-case-insensitively-hook-also-affects-subsequent-matched-menus---script-function"></a>
#### 2. Substrings are compared case-insensitively; hook also affects subsequent matched menus. - script function

**Parameters and execution flow:**

- Substrings are compared case-insensitively; hook also affects subsequent matched menus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

<a name="uo-automenu-3-register-a-hook-for-the-duration-of-this-task-then-delete-all-hooks-for-this-client---script-class"></a>
#### 3. Register a hook for the duration of this task, then delete all hooks for this client. - script class

**Parameters and execution flow:**

- Register a hook for the duration of this task, then delete all hooks for this client.
- Other script actions can be performed before the menu appears.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-automenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-automenu-uoautomenuprompt-choice--uoautomenuanyany"></a>
#### `UO.AutoMenu(prompt, choice)` — `UO.AutoMenu(Any,Any)`

**Parameters:** `prompt` (Any), `choice` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](EN-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Українська](UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Русский](RU-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [English](EN-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Deutsch](DE-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Français](FR-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Italiano](IT-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Español](ES-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [日本語](JA-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [한국어](KO-UO-Topic-menus-context-menus#uocancelallmenuhooks)

<a name="uo-cancelallmenuhooks-c-signatures"></a>
### C# signatures

```csharp
void UO.CancelAllMenuHooks();
```

Removes all registered automatic hooks from old client server menus.

<a name="uo-cancelallmenuhooks-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-cancelallmenuhooks-return-value"></a>
### Return value

void - no return value.

<a name="uo-cancelallmenuhooks-behavior"></a>
### Behavior

- Calls ClearMenuHooks manager. Single and persistent selection rules are removed, including AutoMenu and WaitMenu. This command does not close already open menus; CloseMenu is used for this.

<a name="uo-cancelallmenuhooks-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-cancelallmenuhooks-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-1-remove-all-hooks---direct-script"></a>
#### 1. Remove all hooks - direct script

**Parameters and execution flow:**

- Removal applies to the entire set of client menu hooks.

```csharp
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-2-restrict-action-automenu---script-function"></a>
#### 2. Restrict action AutoMenu - script function

**Parameters and execution flow:**

- The hook is immediately removed; future matched menus are no longer automatically selected.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="uo-cancelallmenuhooks-3-stop-automatic-selection-and-close-menu---script-class"></a>
#### 3. Stop automatic selection and close menu - script class

**Parameters and execution flow:**

- The first command removes hooks; the second separately cancels open old menus.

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelallmenuhooks-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-cancelallmenuhooks-uocancelallmenuhooks--uocancelallmenuhooks"></a>
#### `UO.CancelAllMenuHooks()` — `UO.CancelAllMenuHooks()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeclearmenuhooks): `bridge.ClearMenuHooks()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelmenu"></a>
## UO.CancelMenu

[Українська](UO-Topic-menus-context-menus#uocancelmenu) · [Русский](RU-UO-Topic-menus-context-menus#uocancelmenu) · [English](EN-UO-Topic-menus-context-menus#uocancelmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uocancelmenu) · [Français](FR-UO-Topic-menus-context-menus#uocancelmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uocancelmenu) · [Español](ES-UO-Topic-menus-context-menus#uocancelmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uocancelmenu) · [日本語](JA-UO-Topic-menus-context-menus#uocancelmenu) · [한국어](KO-UO-Topic-menus-context-menus#uocancelmenu)

<a name="uo-cancelmenu-c-signatures"></a>
### C# signatures

```csharp
void UO.CancelMenu();
```

Removes all registered automatic hooks from old client server menus.

<a name="uo-cancelmenu-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-cancelmenu-return-value"></a>
### Return value

void - no return value.

<a name="uo-cancelmenu-behavior"></a>
### Behavior

- Calls ClearMenuHooks manager. Single and persistent selection rules are removed, including AutoMenu and WaitMenu. This command does not close already open menus; CloseMenu is used for this.

<a name="uo-cancelmenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-cancelmenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

<a name="uo-cancelmenu-1-remove-all-hooks---direct-script"></a>
#### 1. Remove all hooks - direct script

**Parameters and execution flow:**

- Removal applies to the entire set of client menu hooks.

```csharp
UO.CancelMenu();
```

<a name="uo-cancelmenu-2-restrict-action-automenu---script-function"></a>
#### 2. Restrict action AutoMenu - script function

**Parameters and execution flow:**

- The hook is immediately removed; future matched menus are no longer automatically selected.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

<a name="uo-cancelmenu-3-stop-automatic-selection-and-close-menu---script-class"></a>
#### 3. Stop automatic selection and close menu - script class

**Parameters and execution flow:**

- The first command removes hooks; the second separately cancels open old menus.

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
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelmenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-cancelmenu-uocancelmenu--uocancelmenu"></a>
#### `UO.CancelMenu()` — `UO.CancelMenu()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeclearmenuhooks): `bridge.ClearMenuHooks()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearcontextmenu"></a>
## UO.ClearContextMenu

[Українська](UO-Topic-menus-context-menus#uoclearcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uoclearcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uoclearcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoclearcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uoclearcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uoclearcontextmenu)

<a name="uo-clearcontextmenu-c-signatures"></a>
### C# signatures

```csharp
void UO.ClearContextMenu();
```

Removes the current local context menu model.

<a name="uo-clearcontextmenu-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-clearcontextmenu-return-value"></a>
### Return value

void - no return value.

<a name="uo-clearcontextmenu-behavior"></a>
### Behavior

- Calls Dispose on ServerMenus.Context if there is a model; a new server menu may appear after the next request. This is not CloseMenu.

<a name="uo-clearcontextmenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clearcontextmenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-1-clear-state---direct-script"></a>
#### 1. Clear state - direct script

**Parameters and execution flow:**

- Removes the current local context menu model.

```csharp
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-2-clear-after-setup---script-function"></a>
#### 2. Clear after setup - script function

**Parameters and execution flow:**

- Remove local context menu after reading snapshot.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="uo-clearcontextmenu-3-re-purge---script-class"></a>
#### 3. Re-Purge - Script Class

**Parameters and execution flow:**

- Clearing an empty set is acceptable and does not create a new setting.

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearcontextmenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clearcontextmenu-uoclearcontextmenu--uoclearcontextmenu"></a>
#### `UO.ClearContextMenu()` — `UO.ClearContextMenu()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgeclearcontextmenu): `bridge.ClearContextMenu()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closemenu"></a>
## UO.CloseMenu

[Українська](UO-Topic-menus-context-menus#uoclosemenu) · [Русский](RU-UO-Topic-menus-context-menus#uoclosemenu) · [English](EN-UO-Topic-menus-context-menus#uoclosemenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uoclosemenu) · [Français](FR-UO-Topic-menus-context-menus#uoclosemenu) · [Italiano](IT-UO-Topic-menus-context-menus#uoclosemenu) · [Español](ES-UO-Topic-menus-context-menus#uoclosemenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoclosemenu) · [日本語](JA-UO-Topic-menus-context-menus#uoclosemenu) · [한국어](KO-UO-Topic-menus-context-menus#uoclosemenu)

<a name="uo-closemenu-c-signatures"></a>
### C# signatures

```csharp
void UO.CloseMenu();
```

Cancels all active old server menus via CancelForYoko.

<a name="uo-closemenu-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-closemenu-return-value"></a>
### Return value

void - no return value.

<a name="uo-closemenu-behavior"></a>
### Behavior

- Iterates through snapshot ServerMenus and discards each model. Does not remove automatic menu hooks and does not close arbitrary gump/interface windows.

<a name="uo-closemenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-closemenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="uo-closemenu-1-cancel-open-menus---direct-script"></a>
#### 1. Cancel open menus - direct script

**Parameters and execution flow:**

- Cancellation applies to old MenuGump/server menus.

```csharp
UO.CloseMenu();
```

<a name="uo-closemenu-2-remove-hooks-and-cancel-menu---script-function"></a>
#### 2. Remove hooks and cancel menu - script function

**Parameters and execution flow:**

- Automatic selection and open menus are handled by separate commands.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="uo-closemenu-3-cancel-after-view---script-class"></a>
#### 3. Cancel After View - Script Class

**Parameters and execution flow:**

- A snapshot of the list is saved in items even after canceling the menu.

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closemenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-closemenu-uoclosemenu--uoclosemenu"></a>
#### `UO.CloseMenu()` — `UO.CloseMenu()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](EN-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeclosemenu): `bridge.CloseMenu()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleentryreply"></a>
## UO.ConsoleEntryReply

[Українська](UO-Topic-menus-context-menus#uoconsoleentryreply) · [Русский](RU-UO-Topic-menus-context-menus#uoconsoleentryreply) · [English](EN-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Deutsch](DE-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Français](FR-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Italiano](IT-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Español](ES-UO-Topic-menus-context-menus#uoconsoleentryreply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoconsoleentryreply) · [日本語](JA-UO-Topic-menus-context-menus#uoconsoleentryreply) · [한국어](KO-UO-Topic-menus-context-menus#uoconsoleentryreply)

<a name="uo-consoleentryreply-c-signatures"></a>
### C# signatures

```csharp
void UO.ConsoleEntryReply(object? text);
```

Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryreply-parameters"></a>
### Parameters

- `text` — The value to be converted to a string. An empty string is sent as an empty response.

<a name="uo-consoleentryreply-return-value"></a>
### Return value

void - no return value.

<a name="uo-consoleentryreply-behavior"></a>
### Behavior

- Both teams head to ReplyServerPrompt. The package type ASCII/Unicode is selected based on the saved server prompt state; The command name does not force a separate encoding. If there is no active prompt, the manager does not send a response.

<a name="uo-consoleentryreply-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-consoleentryreply-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-1-answer-to-prompt---direct-script"></a>
#### 1. Answer to prompt - direct script

**Parameters and execution flow:**

- Sending refers to the current server input request.

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-2-empty-response---script-function"></a>
#### 2. Empty response - script function

**Parameters and execution flow:**

- Empty text is sent to the manager as an empty response.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="uo-consoleentryreply-3-response-from-variable---script-class"></a>
#### 3. Response from variable - script class

**Parameters and execution flow:**

- The variable name does not affect the selected server prompt format.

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleentryreply-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-consoleentryreply-uoconsoleentryreplytext--uoconsoleentryreplyany"></a>
#### `UO.ConsoleEntryReply(text)` — `UO.ConsoleEntryReply(Any)`

**Parameters:** `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgereplyserverprompt): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Українська](UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Русский](RU-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [English](EN-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Deutsch](DE-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Français](FR-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Italiano](IT-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Español](ES-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [日本語](JA-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [한국어](KO-UO-Topic-menus-context-menus#uoconsoleentryunicodereply)

<a name="uo-consoleentryunicodereply-c-signatures"></a>
### C# signatures

```csharp
void UO.ConsoleEntryUnicodeReply(object? text);
```

Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryunicodereply-parameters"></a>
### Parameters

- `text` — The value to be converted to a string. An empty string is sent as an empty response.

<a name="uo-consoleentryunicodereply-return-value"></a>
### Return value

void - no return value.

<a name="uo-consoleentryunicodereply-behavior"></a>
### Behavior

- Both teams head to ReplyServerPrompt. The package type ASCII/Unicode is selected based on the saved server prompt state; The command name does not force a separate encoding. If there is no active prompt, the manager does not send a response.

<a name="uo-consoleentryunicodereply-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-consoleentryunicodereply-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-1-answer-to-prompt---direct-script"></a>
#### 1. Answer to prompt - direct script

**Parameters and execution flow:**

- Sending refers to the current server input request.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-2-empty-response---script-function"></a>
#### 2. Empty response - script function

**Parameters and execution flow:**

- Empty text is sent to the manager as an empty response.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="uo-consoleentryunicodereply-3-response-from-variable---script-class"></a>
#### 3. Response from variable - script class

**Parameters and execution flow:**

- The variable name does not affect the selected server prompt format.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleentryunicodereply-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-consoleentryunicodereply-uoconsoleentryunicodereplytext--uoconsoleentryunicodereplyany"></a>
#### `UO.ConsoleEntryUnicodeReply(text)` — `UO.ConsoleEntryUnicodeReply(Any)`

**Parameters:** `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgereplyserverprompt): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcontextmenu"></a>
## UO.GetContextMenu

[Українська](UO-Topic-menus-context-menus#uogetcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uogetcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uogetcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uogetcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uogetcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uogetcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uogetcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uogetcontextmenu)

<a name="uo-getcontextmenu-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetContextMenu();
```

Reads the item strings of the current context menu model.

<a name="uo-getcontextmenu-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getcontextmenu-return-value"></a>
### Return value

Array of strings from ServerMenus.Context.GetYokoItems(); if there is no model, an empty array.

<a name="uo-getcontextmenu-behavior"></a>
### Behavior

- Does not send RequestContextMenu and does not wait for a server response. To get a new menu, first request it separately and wait for the model to appear. ClearContextMenu deletes the model after reading.

<a name="uo-getcontextmenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getcontextmenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetContextMenu();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontextmenu-1-read-current-menu---direct-script"></a>
#### 1. Read current menu - direct script

**Parameters and execution flow:**

- The existing model is read.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontextmenu-2-request-and-read-later---script-function"></a>
#### 2. Request and Read Later - Script Function

**Parameters and execution flow:**

- 500 ms - example pause, not a guarantee of a server response; an empty array is acceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getcontextmenu-3-snapshot-before-cleanup---script-class"></a>
#### 3. Snapshot Before Cleanup - Script Class

**Parameters and execution flow:**

- The saved array does not disappear after clearing the menu model.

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcontextmenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getcontextmenu-uogetcontextmenu--uogetcontextmenu"></a>
#### `UO.GetContextMenu()` — `UO.GetContextMenu()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetContextMenu())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetcontextmenu): `bridge.GetContextMenu()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlastmenuitems"></a>
## UO.GetLastMenuItems

[Українська](UO-Topic-menus-context-menus#uogetlastmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uogetlastmenuitems) · [English](EN-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uogetlastmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetlastmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uogetlastmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uogetlastmenuitems)

<a name="uo-getlastmenuitems-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetLastMenuItems();
```

Reads the items of the already open old server menu.

<a name="uo-getlastmenuitems-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getlastmenuitems-return-value"></a>
### Return value

Array of strings. Item name/description lines GetYokoItems. Missing a suitable menu results in an empty array.

<a name="uo-getlastmenuitems-behavior"></a>
### Behavior

- The last photo menu ServerMenus is selected. The command does not open the menu, does not place a hook, and does not select an item. This is not a context menu or a regular server gump.
- The order corresponds to the points of the model. The list is a snapshot; subsequent menu changes do not update the saved array.

<a name="uo-getlastmenuitems-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getlastmenuitems-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetLastMenuItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlastmenuitems-1-display-all-items---direct-script"></a>
#### 1. Display all items - direct script

**Parameters and execution flow:**

- An empty array is loop safe.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlastmenuitems-2-the-first-point-is-the-script-function"></a>
#### 2. The first point is the script function

**Parameters and execution flow:**

- The index 0 is read only after checking the size.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlastmenuitems-3-save-snapshot-before-closing---script-class"></a>
#### 3. Save Snapshot Before Closing - Script Class

**Parameters and execution flow:**

- The array remains available after canceling the server menu.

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
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlastmenuitems-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getlastmenuitems-uogetlastmenuitems--uogetlastmenuitems"></a>
#### `UO.GetLastMenuItems()` — `UO.GetLastMenuItems()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](EN-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetlastmenuitems): `bridge.GetLastMenuItems()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmenuitems"></a>
## UO.GetMenuItems

[Українська](UO-Topic-menus-context-menus#uogetmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uogetmenuitems) · [English](EN-UO-Topic-menus-context-menus#uogetmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uogetmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uogetmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uogetmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uogetmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uogetmenuitems)

<a name="uo-getmenuitems-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetMenuItems(object? caption);
```

Reads the items of the already open old server menu.

<a name="uo-getmenuitems-parameters"></a>
### Parameters

- `caption` — Substring of the title of the old server menu; search OrdinalIgnoreCase. An empty line matches any header.

<a name="uo-getmenuitems-return-value"></a>
### Return value

Array of strings. Item name/description lines GetYokoItems. Missing a suitable menu results in an empty array.

<a name="uo-getmenuitems-behavior"></a>
### Behavior

- The last non-Disposed menu with the matching title substring is selected. The command does not open the menu, does not place a hook, and does not select an item. This is not a context menu or a regular server gump.
- The order corresponds to the points of the model. The list is a snapshot; subsequent menu changes do not update the saved array.

<a name="uo-getmenuitems-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getmenuitems-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetMenuItems("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitems-1-display-all-items---direct-script"></a>
#### 1. Display all items - direct script

**Parameters and execution flow:**

- An empty array is loop safe.

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitems-2-the-first-point-is-the-script-function"></a>
#### 2. The first point is the script function

**Parameters and execution flow:**

- The index 0 is read only after checking the size.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitems-3-save-snapshot-before-closing---script-class"></a>
#### 3. Save Snapshot Before Closing - Script Class

**Parameters and execution flow:**

- The array remains available after canceling the server menu.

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
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmenuitems-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getmenuitems-uogetmenuitemscaption--uogetmenuitemsany"></a>
#### `UO.GetMenuItems(caption)` — `UO.GetMenuItems(Any)`

**Parameters:** `caption` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetMenuItems(Text(0), false))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetmenuitems): `bridge.GetMenuItems(Text(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmenuitemsex"></a>
## UO.GetMenuItemsEx

[Українська](UO-Topic-menus-context-menus#uogetmenuitemsex) · [Русский](RU-UO-Topic-menus-context-menus#uogetmenuitemsex) · [English](EN-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Français](FR-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Italiano](IT-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Español](ES-UO-Topic-menus-context-menus#uogetmenuitemsex) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitemsex) · [日本語](JA-UO-Topic-menus-context-menus#uogetmenuitemsex) · [한국어](KO-UO-Topic-menus-context-menus#uogetmenuitemsex)

<a name="uo-getmenuitemsex-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetMenuItemsEx(object? caption);
```

Reads the items of the already open old server menu.

<a name="uo-getmenuitemsex-parameters"></a>
### Parameters

- `caption` — Substring of the title of the old server menu; search OrdinalIgnoreCase. An empty line matches any header.

<a name="uo-getmenuitemsex-return-value"></a>
### Return value

Array of strings. Strings graphicHex|hueHex|index|name, for example 0x0001|0x0000|1|choice. Missing a suitable menu results in an empty array.

<a name="uo-getmenuitemsex-behavior"></a>
### Behavior

- The last non-Disposed menu with the matching title substring is selected. The command does not open the menu, does not place a hook, and does not select an item. This is not a context menu or a regular server gump.
- The order corresponds to the points of the model. The list is a snapshot; subsequent menu changes do not update the saved array.

<a name="uo-getmenuitemsex-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getmenuitemsex-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetMenuItemsEx("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitemsex-1-display-all-items---direct-script"></a>
#### 1. Display all items - direct script

**Parameters and execution flow:**

- An empty array is loop safe.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitemsex-2-the-first-point-is-the-script-function"></a>
#### 2. The first point is the script function

**Parameters and execution flow:**

- The index 0 is read only after checking the size.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitemsex-3-save-snapshot-before-closing---script-class"></a>
#### 3. Save Snapshot Before Closing - Script Class

**Parameters and execution flow:**

- The array remains available after canceling the server menu.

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmenuitemsex-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getmenuitemsex-uogetmenuitemsexcaption--uogetmenuitemsexany"></a>
#### `UO.GetMenuItemsEx(caption)` — `UO.GetMenuItemsEx(Any)`

**Parameters:** `caption` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetMenuItems(Text(0), true))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetmenuitems): `bridge.GetMenuItems(Text(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-menuhookpresent"></a>
## UO.MenuHookPresent

[Українська](UO-Topic-menus-context-menus#uomenuhookpresent) · [Русский](RU-UO-Topic-menus-context-menus#uomenuhookpresent) · [English](EN-UO-Topic-menus-context-menus#uomenuhookpresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uomenuhookpresent) · [Français](FR-UO-Topic-menus-context-menus#uomenuhookpresent) · [Italiano](IT-UO-Topic-menus-context-menus#uomenuhookpresent) · [Español](ES-UO-Topic-menus-context-menus#uomenuhookpresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uomenuhookpresent) · [日本語](JA-UO-Topic-menus-context-menus#uomenuhookpresent) · [한국어](KO-UO-Topic-menus-context-menus#uomenuhookpresent)

<a name="uo-menuhookpresent-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.MenuHookPresent();
```

Reads the presence of registered menu hooks.

<a name="uo-menuhookpresent-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-menuhookpresent-return-value"></a>
### Return value

Numeric flag int: 1 - _manager.HasMenuHooks, 0 - no hooks. The menu itself may still be missing.

<a name="uo-menuhookpresent-behavior"></a>
### Behavior

- Reads the presence of registered menu hooks. Doesn't wait for a menu, doesn't check for server gump, and doesn't consume a hook.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-menuhookpresent-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-menuhookpresent-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menuhookpresent-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the presence of registered menu hooks.

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="uo-menuhookpresent-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Reads the presence of registered menu hooks. Doesn't wait for a menu, doesn't check for server gump, and doesn't consume a hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
```

<a name="uo-menuhookpresent-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-menuhookpresent-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-menuhookpresent-uomenuhookpresent--uomenuhookpresent"></a>
#### `UO.MenuHookPresent()` — `UO.MenuHookPresent()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgemenuhookpresent): `bridge.MenuHookPresent()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-menupresent"></a>
## UO.MenuPresent

[Українська](UO-Topic-menus-context-menus#uomenupresent) · [Русский](RU-UO-Topic-menus-context-menus#uomenupresent) · [English](EN-UO-Topic-menus-context-menus#uomenupresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uomenupresent) · [Français](FR-UO-Topic-menus-context-menus#uomenupresent) · [Italiano](IT-UO-Topic-menus-context-menus#uomenupresent) · [Español](ES-UO-Topic-menus-context-menus#uomenupresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uomenupresent) · [日本語](JA-UO-Topic-menus-context-menus#uomenupresent) · [한국어](KO-UO-Topic-menus-context-menus#uomenupresent)

<a name="uo-menupresent-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.MenuPresent();
```

MenuPresent directly calls WaitingMenu.

<a name="uo-menupresent-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-menupresent-return-value"></a>
### Return value

Numeric flag int: 1 - there is a server menu, 0 - no.

<a name="uo-menupresent-behavior"></a>
### Behavior

- MenuPresent directly calls WaitingMenu. Does not check GetGumpsCount, context menus or registered hooks.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-menupresent-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-menupresent-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menupresent-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- MenuPresent directly calls WaitingMenu.

```csharp
UO.Print(UO.MenuPresent());
```

<a name="uo-menupresent-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- MenuPresent directly calls WaitingMenu. Does not check GetGumpsCount, context menus or registered hooks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-menupresent-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-menupresent-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-menupresent-uomenupresent--uomenupresent"></a>
#### `UO.MenuPresent()` — `UO.MenuPresent()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgemenupresent): `bridge.MenuPresent()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-requestcontextmenu"></a>
## UO.RequestContextMenu

[Українська](UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Русский](RU-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [English](EN-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Deutsch](DE-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Français](FR-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Italiano](IT-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Español](ES-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [日本語](JA-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [한국어](KO-UO-Topic-menus-context-menus#uorequestcontextmenu-1)

<a name="uo-requestcontextmenu-c-signatures"></a>
### C# signatures

```csharp
void UO.RequestContextMenu(object? objID);
```

Requests the object's context menu.

<a name="uo-requestcontextmenu-parameters"></a>
### Parameters

- `objID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-requestcontextmenu-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-requestcontextmenu-behavior"></a>
### Behavior

- An explicit script request requires no Shift key and ignores the GUI HoldShiftForContext preference. Read its response separately with GetContextMenu; it does not select an entry. Ordinary GUI clicks retain their Shift check.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="uo-requestcontextmenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-requestcontextmenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="uo-requestcontextmenu-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the object's context menu.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- An explicit script request requires no Shift key and ignores the GUI HoldShiftForContext preference. Read its response separately with GetContextMenu; it does not select an entry. Ordinary GUI clicks retain their Shift check.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-requestcontextmenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-requestcontextmenu-uorequestcontextmenuobjid--uorequestcontextmenuany"></a>
#### `UO.RequestContextMenu(objID)` — `UO.RequestContextMenu(Any)`

**Parameters:** `objID` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-14).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](EN-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgerequestcontextmenu): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setcontextmenuhook"></a>
## UO.SetContextMenuHook

[Українська](UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Русский](RU-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [English](EN-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Deutsch](DE-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Français](FR-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Italiano](IT-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Español](ES-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [日本語](JA-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [한국어](KO-UO-Topic-menus-context-menus#uosetcontextmenuhook)

<a name="uo-setcontextmenuhook-c-signatures"></a>
### C# signatures

```csharp
void UO.SetContextMenuHook(object? menuID, object? entryNumber);
```

Registers a one-time selection of a context menu item.

<a name="uo-setcontextmenuhook-parameters"></a>
### Parameters

- `menuID` — Serial of the menu object, converted to uint; 0 fits any serial. This is not server gump ID.
- `entryNumber` — Zero point index; a negative value disables the pending context hook. 0..GetArrayLength(UO.GetContextMenu())-1.

<a name="uo-setcontextmenuhook-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-setcontextmenuhook-behavior"></a>
### Behavior

- Bridge passes data to _manager.SetContextMenuHook, where _contextMenuSerial/_contextMenuEntry is stored. The ProcessMenuHooks handler waits for an existing matching context menu.
- If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

<a name="uo-setcontextmenuhook-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setcontextmenuhook-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Registers a one-time selection of a context menu item.

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge passes data to _manager.SetContextMenuHook, where _contextMenuSerial/_contextMenuEntry is stored. The ProcessMenuHooks handler waits for an existing matching context menu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="uo-setcontextmenuhook-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- If SelectYokoItem is successful, the fields are cleared to 0/-1. The menu is not requested by this setter: use RequestContextMenu alone. The call itself does not block or confirm the server action.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setcontextmenuhook-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-setcontextmenuhook-uosetcontextmenuhookmenuid-entrynumber--uosetcontextmenuhookanyany"></a>
#### `UO.SetContextMenuHook(menuID, entryNumber)` — `UO.SetContextMenuHook(Any,Any)`

**Parameters:** `menuID` (Any), `entryNumber` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesetcontextmenuhook): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitmenu"></a>
## UO.WaitMenu

[Українська](UO-Topic-menus-context-menus#uowaitmenu-1) · [Русский](RU-UO-Topic-menus-context-menus#uowaitmenu-1) · [English](EN-UO-Topic-menus-context-menus#uowaitmenu-1) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaitmenu-1) · [Français](FR-UO-Topic-menus-context-menus#uowaitmenu-1) · [Italiano](IT-UO-Topic-menus-context-menus#uowaitmenu-1) · [Español](ES-UO-Topic-menus-context-menus#uowaitmenu-1) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaitmenu-1) · [日本語](JA-UO-Topic-menus-context-menus#uowaitmenu-1) · [한국어](KO-UO-Topic-menus-context-menus#uowaitmenu-1)

<a name="uo-waitmenu-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitMenu(object? menuCaption, object? elementCaption);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2, object? prompt3, object? choice3);
```

Registers up to three one-time menu hooks.

<a name="uo-waitmenu-parameters"></a>
### Parameters

- `menuCaption / prompt1 / prompt2 / prompt3` — Server menu title template string. Pairs are passed in order header, element.
- `menuCaption` — Server menu title template string. Pairs are passed in order header, element.
- `prompt1` — Server menu title template string. Pairs are passed in order header, element.
- `prompt2` — Server menu title template string. Pairs are passed in order header, element.
- `prompt3` — Server menu title template string. Pairs are passed in order header, element.
- `elementCaption / choice1 / choice2 / choice3` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `elementCaption` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `choice1` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `choice2` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `choice3` — Line for selecting an element for the corresponding header. Not the ID regular gump button.

<a name="uo-waitmenu-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-waitmenu-behavior"></a>
### Behavior

- Each pair is passed to _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes a one-time hook; AutoMenu/two-argument VendorMenu use a constant hook.
- Does not block the script until the menu appears. Hook is consumed by the manager when the menu is suitable; the result of execution by the server is not returned. For a menu use WaitingMenu, for hooks - MenuHookPresent.
- For menu/choice forms, the manager selects the first menu whose title contains prompt, case insensitive; SessionMenu selects the first item whose name contains choice, also case insensitive. Blank text is suitable for anyone; numeric text is a fragment of the name, not an index. A successful selection sends a response and closes the local menu. A one-time hook is deleted only after a successful selection; a permanent hook remains.

<a name="uo-waitmenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-waitmenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Registers up to three one-time menu hooks.

```csharp
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Each pair is passed to _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes a one-time hook; AutoMenu/two-argument VendorMenu use a constant hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

<a name="uo-waitmenu-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not block the script until the menu appears. Hook is consumed by the manager when the menu is suitable; the result of execution by the server is not returned. For a menu use WaitingMenu, for hooks - MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitmenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenuanyany"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(Any,Any)`

**Parameters:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgewaitmenu): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a name="uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenustringstring"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(String,String)`

**Parameters:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](EN-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuowaitmenu).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a name="uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2--uowaitmenustringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2)` — `UO.WaitMenu(String,String,String,String)`

**Parameters:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuowaitmenu).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a name="uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2-prompt3-choice3--uowaitmenustringstringstringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3)` — `UO.WaitMenu(String,String,String,String,String,String)`

**Parameters:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String), `prompt3` (String), `choice3` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuowaitmenu).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittextentry"></a>
## UO.WaitTextEntry

[Українська](UO-Topic-menus-context-menus#uowaittextentry) · [Русский](RU-UO-Topic-menus-context-menus#uowaittextentry) · [English](EN-UO-Topic-menus-context-menus#uowaittextentry) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaittextentry) · [Français](FR-UO-Topic-menus-context-menus#uowaittextentry) · [Italiano](IT-UO-Topic-menus-context-menus#uowaittextentry) · [Español](ES-UO-Topic-menus-context-menus#uowaittextentry) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaittextentry) · [日本語](JA-UO-Topic-menus-context-menus#uowaittextentry) · [한국어](KO-UO-Topic-menus-context-menus#uowaittextentry)

<a name="uo-waittextentry-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitTextEntry(object? value);
```

Tries to write text to the textentry of the current gump.

<a name="uo-waittextentry-parameters"></a>
### Parameters

- `value` — Text through ToString; saved as transmitted.

<a name="uo-waittextentry-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-waittextentry-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility calls SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 is not a normal null index: writing is only possible if an existing field maps to such ID in the gump implementation.
- Doesn't wait for a future gump, doesn't open a prompt, and doesn't register a hook. If there is no matching field, SetGumpValue displays a message. For a known field, use SetGump with an explicit ID/index.

<a name="uo-waittextentry-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-waittextentry-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitTextEntry");
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Tries to write text to the textentry of the current gump.

```csharp
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility calls SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 is not a normal null index: writing is only possible if an existing field maps to such ID in the gump implementation.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittextentry-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Doesn't wait for a future gump, doesn't open a prompt, and doesn't register a hook. If there is no matching field, SetGumpValue displays a message. For a known field, use SetGump with an explicit ID/index.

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittextentry-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-waittextentry-uowaittextentryvalue--uowaittextentryany"></a>
#### `UO.WaitTextEntry(value)` — `UO.WaitTextEntry(Any)`

**Parameters:** `value` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-17).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgesetgumpvalue): `bridge.SetGumpValue(-1, "textentry", -1, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waittextentry": bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitingformenu"></a>
## UO.WaitingForMenu

[Українська](UO-Topic-menus-context-menus#uowaitingformenu) · [Русский](RU-UO-Topic-menus-context-menus#uowaitingformenu) · [English](EN-UO-Topic-menus-context-menus#uowaitingformenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaitingformenu) · [Français](FR-UO-Topic-menus-context-menus#uowaitingformenu) · [Italiano](IT-UO-Topic-menus-context-menus#uowaitingformenu) · [Español](ES-UO-Topic-menus-context-menus#uowaitingformenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaitingformenu) · [日本語](JA-UO-Topic-menus-context-menus#uowaitingformenu) · [한국어](KO-UO-Topic-menus-context-menus#uowaitingformenu)

<a name="uo-waitingformenu-c-signatures"></a>
### C# signatures

```csharp
int UO.WaitingForMenu(object? delay);
int UO.WaitingForMenu(object? delay, object? menuCount);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu, object? menuName);
int UO.WaitingForMenu(object? delayValue, object? menuCountValue, object? blockMenuValue, object? menuNameValue, object? skillOrSerial);
```

The required number of server menu appearances is limited.

<a name="uo-waitingformenu-parameters"></a>
### Parameters

- `delay` — int timeout in milliseconds, negative becomes 0. Even with 0 one check is performed.
- `delayValue` — int timeout in milliseconds, negative becomes 0. Even with 0 one check is performed.
- `menuCount` — Optional number of appearances, minimum 1; default is 1. This is not the number of menu items.
- `menuCountValue` — Optional number of appearances, minimum 1; default is 1. This is not the number of menu items.
- `blockMenu` — An optional non-zero number closes the menu when the condition is met; 0 leaves him.
- `blockMenuValue` — An optional non-zero number closes the menu when the condition is met; 0 leaves him.
- `menuName` - Optional exact title, case sensitive; empty allows anyone.
- `menuNameValue` - Optional exact title, case sensitive; empty allows anyone.
- `skillOrSerial` - Optional last argument: TriggerWaitAction can first use a skill by name or an object by serial. By default 0 - no action.

<a name="uo-waitingformenu-return-value"></a>
### Return value

Numeric flag int: 1 - at least menuCount different occurrences are noticed and the last one has the desired title; 0 - timeout. The existing menu can be counted immediately.

<a name="uo-waitingformenu-behavior"></a>
### Behavior

- After TriggerWaitAction reads GetLastMenuIdentity; the new identity increases the counter. An empty identity resets the memory of the previous one, so the same menu can be counted again after closing/reopening.
- The count boundary is checked only with a new identity. If and matches, blockMenu closes the menu. Between checks UO.Wait until 25 ms; the header is checked by Ordinal, not substring.

<a name="uo-waitingformenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-waitingformenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.WaitingForMenu(3000);
UO.Print("WaitingForMenu: " + Convert.ToString(result));
```

<a name="uo-waitingformenu-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- The required number of server menu appearances is limited.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

<a name="uo-waitingformenu-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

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

<a name="uo-waitingformenu-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The count boundary is checked only with a new identity. If and matches, blockMenu closes the menu. Between checks UO.Wait until 25 ms; the header is checked by Ordinal, not substring.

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
<a name="uo-waitingformenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-waitingformenu-uowaitingformenudelay--uowaitingformenuany"></a>
#### `UO.WaitingForMenu(delay)` — `UO.WaitingForMenu(Any)`

**Parameters:** `delay` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay) => WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount--uowaitingformenuanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount)` — `UO.WaitingForMenu(Any,Any)`

**Parameters:** `delay` (Any), `menuCount` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount) => WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount-blockmenu--uowaitingformenuanyanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount, blockMenu)` — `UO.WaitingForMenu(Any,Any,Any)`

**Parameters:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount-blockmenu-menuname--uowaitingformenuanyanyanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount, blockMenu, menuName)` — `UO.WaitingForMenu(Any,Any,Any,Any)`

**Parameters:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any), `menuName` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuowaitingformenu-1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName) => WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelayvalue-menucountvalue-blockmenuvalue-menunamevalue-skillorserial--uowaitingformenuanyanyanyanyany"></a>
#### `UO.WaitingForMenu(delayValue, menuCountValue, blockMenuValue, menuNameValue, skillOrSerial)` — `UO.WaitingForMenu(Any,Any,Any,Any,Any)`

**Parameters:** `delayValue` (Any), `menuCountValue` (Any), `blockMenuValue` (Any), `menuNameValue` (Any), `skillOrSerial` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(delayValue)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `menuNameValue.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuotriggerwaitaction): `TriggerWaitAction(skillOrSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`](EN-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetlastmenuidentity): `bridge.GetLastMenuIdentity()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`](EN-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetlastmenucaption): `bridge.GetLastMenuCaption()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](EN-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeclosemenu): `bridge.CloseMenu()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgewait): `bridge.Wait(Math.Min(25, Math.Max(1, delay)))`.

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

---

<a name="uo-waitingmenu"></a>
## UO.WaitingMenu

[Українська](UO-Topic-menus-context-menus#uowaitingmenu) · [Русский](RU-UO-Topic-menus-context-menus#uowaitingmenu) · [English](EN-UO-Topic-menus-context-menus#uowaitingmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaitingmenu) · [Français](FR-UO-Topic-menus-context-menus#uowaitingmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uowaitingmenu) · [Español](ES-UO-Topic-menus-context-menus#uowaitingmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaitingmenu) · [日本語](JA-UO-Topic-menus-context-menus#uowaitingmenu) · [한국어](KO-UO-Topic-menus-context-menus#uowaitingmenu)

<a name="uo-waitingmenu-c-signatures"></a>
### C# signatures

```csharp
int UO.WaitingMenu();
```

Reads _world.ServerMenus.Snapshot().Length != 0.

<a name="uo-waitingmenu-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-waitingmenu-return-value"></a>
### Return value

Numeric flag int: 1 - ServerMenus has at least one menu, 0 - does not. This is having a menu, not waiting for a script.

<a name="uo-waitingmenu-behavior"></a>
### Behavior

- Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separate from regular server gumps and context menus.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-waitingmenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-waitingmenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.WaitingMenu();
UO.Print("WaitingMenu: " + Convert.ToString(result));
```

<a name="uo-waitingmenu-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

<a name="uo-waitingmenu-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separate from regular server gumps and context menus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitingmenu-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitingmenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-waitingmenu-uowaitingmenu--uowaitingmenu"></a>
#### `UO.WaitingMenu()` — `UO.WaitingMenu()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingMenu`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingmenu).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgewaitingmenu): `bridge.WaitingMenu()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => bridge.WaitingMenu();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
