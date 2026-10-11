[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Menus & Context Menus

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Old menus, context menus and text input. These are separate mechanisms; take the item number from the answer of the desired menu.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| AutoMenu | [UO.AutoMenu](EN-API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](EN-API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](EN-API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](EN-API-UO-CancelAllMenuHooks) |
| Menu Items | [UO.GetMenuItems](EN-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](EN-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](EN-API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](EN-API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](EN-API-UO-GetContextMenu) · [UO.ClearContextMenu](EN-API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](EN-API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](EN-API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## All theme commands

### Menus

[UO.AutoMenu](EN-API-UO-AutoMenu) · [UO.WaitMenu](EN-API-UO-WaitMenu) · [UO.GetMenuItems](EN-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](EN-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](EN-API-UO-GetLastMenuItems) · [UO.MenuHookPresent](EN-API-UO-MenuHookPresent) · [UO.MenuPresent](EN-API-UO-MenuPresent) · [UO.CancelAllMenuHooks](EN-API-UO-CancelAllMenuHooks) · [UO.CancelMenu](EN-API-UO-CancelMenu) · [UO.CloseMenu](EN-API-UO-CloseMenu) · [UO.WaitingForMenu](EN-API-UO-WaitingForMenu) · [UO.WaitingMenu](EN-API-UO-WaitingMenu)

### Context Menu

[UO.GetContextMenu](EN-API-UO-GetContextMenu) · [UO.RequestContextMenu](EN-API-UO-RequestContextMenu) · [UO.SetContextMenuHook](EN-API-UO-SetContextMenuHook) · [UO.ClearContextMenu](EN-API-UO-ClearContextMenu)

### Text Entry

[UO.WaitTextEntry](EN-API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](EN-API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](EN-API-UO-ConsoleEntryUnicodeReply)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.RequestContextMenu

[Parameters, result and all scenarios](EN-API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Parameters, result and all scenarios](EN-API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
