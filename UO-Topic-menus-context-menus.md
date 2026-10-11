[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Меню та контекстні меню

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Старе меню, контекстне меню та введення тексту. Це окремі механізми; номер пункту беріть із відповіді потрібного меню.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| AutoMenu | [UO.AutoMenu](API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](API-UO-CancelAllMenuHooks) |
| Пункти меню | [UO.GetMenuItems](API-UO-GetMenuItems) · [UO.GetMenuItemsEx](API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](API-UO-GetContextMenu) · [UO.ClearContextMenu](API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Меню

[UO.AutoMenu](API-UO-AutoMenu) · [UO.WaitMenu](API-UO-WaitMenu) · [UO.GetMenuItems](API-UO-GetMenuItems) · [UO.GetMenuItemsEx](API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](API-UO-GetLastMenuItems) · [UO.MenuHookPresent](API-UO-MenuHookPresent) · [UO.MenuPresent](API-UO-MenuPresent) · [UO.CancelAllMenuHooks](API-UO-CancelAllMenuHooks) · [UO.CancelMenu](API-UO-CancelMenu) · [UO.CloseMenu](API-UO-CloseMenu) · [UO.WaitingForMenu](API-UO-WaitingForMenu) · [UO.WaitingMenu](API-UO-WaitingMenu)

### Контекстне меню

[UO.GetContextMenu](API-UO-GetContextMenu) · [UO.RequestContextMenu](API-UO-RequestContextMenu) · [UO.SetContextMenuHook](API-UO-SetContextMenuHook) · [UO.ClearContextMenu](API-UO-ClearContextMenu)

### Введення тексту

[UO.WaitTextEntry](API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](API-UO-ConsoleEntryUnicodeReply)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.RequestContextMenu

[Параметри, результат та всі сценарії](API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Параметри, результат та всі сценарії](API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
