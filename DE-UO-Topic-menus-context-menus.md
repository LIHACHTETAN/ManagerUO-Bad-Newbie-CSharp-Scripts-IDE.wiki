[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Menüs und Kontextmenüs

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Alte Menüs, Kontextmenüs und Texteingabe. Dies sind separate Mechanismen; Entnehmen Sie die Artikelnummer aus der Antwort des gewünschten Menüs.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| AutoMenu | [UO.AutoMenu](DE-API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](DE-API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](DE-API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](DE-API-UO-CancelAllMenuHooks) |
| Menüelemente | [UO.GetMenuItems](DE-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](DE-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](DE-API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](DE-API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](DE-API-UO-GetContextMenu) · [UO.ClearContextMenu](DE-API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](DE-API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](DE-API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Menüs

[UO.AutoMenu](DE-API-UO-AutoMenu) · [UO.WaitMenu](DE-API-UO-WaitMenu) · [UO.GetMenuItems](DE-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](DE-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](DE-API-UO-GetLastMenuItems) · [UO.MenuHookPresent](DE-API-UO-MenuHookPresent) · [UO.MenuPresent](DE-API-UO-MenuPresent) · [UO.CancelAllMenuHooks](DE-API-UO-CancelAllMenuHooks) · [UO.CancelMenu](DE-API-UO-CancelMenu) · [UO.CloseMenu](DE-API-UO-CloseMenu) · [UO.WaitingForMenu](DE-API-UO-WaitingForMenu) · [UO.WaitingMenu](DE-API-UO-WaitingMenu)

### Kontextmenü

[UO.GetContextMenu](DE-API-UO-GetContextMenu) · [UO.RequestContextMenu](DE-API-UO-RequestContextMenu) · [UO.SetContextMenuHook](DE-API-UO-SetContextMenuHook) · [UO.ClearContextMenu](DE-API-UO-ClearContextMenu)

### Texteingabe

[UO.WaitTextEntry](DE-API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](DE-API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](DE-API-UO-ConsoleEntryUnicodeReply)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.RequestContextMenu

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
