[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Меню и контекстные меню

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Старые меню, контекстные меню и ввод текста. Это отдельные механизмы; номер пункта берите из ответа нужного меню.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| AutoMenu | [UO.AutoMenu](RU-API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](RU-API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](RU-API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](RU-API-UO-CancelAllMenuHooks) |
| Пункты меню | [UO.GetMenuItems](RU-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](RU-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](RU-API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](RU-API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](RU-API-UO-GetContextMenu) · [UO.ClearContextMenu](RU-API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](RU-API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](RU-API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## Все команды темы

### Меню

[UO.AutoMenu](RU-API-UO-AutoMenu) · [UO.WaitMenu](RU-API-UO-WaitMenu) · [UO.GetMenuItems](RU-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](RU-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](RU-API-UO-GetLastMenuItems) · [UO.MenuHookPresent](RU-API-UO-MenuHookPresent) · [UO.MenuPresent](RU-API-UO-MenuPresent) · [UO.CancelAllMenuHooks](RU-API-UO-CancelAllMenuHooks) · [UO.CancelMenu](RU-API-UO-CancelMenu) · [UO.CloseMenu](RU-API-UO-CloseMenu) · [UO.WaitingForMenu](RU-API-UO-WaitingForMenu) · [UO.WaitingMenu](RU-API-UO-WaitingMenu)

### Контекстное меню

[UO.GetContextMenu](RU-API-UO-GetContextMenu) · [UO.RequestContextMenu](RU-API-UO-RequestContextMenu) · [UO.SetContextMenuHook](RU-API-UO-SetContextMenuHook) · [UO.ClearContextMenu](RU-API-UO-ClearContextMenu)

### Ввод текста

[UO.WaitTextEntry](RU-API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](RU-API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](RU-API-UO-ConsoleEntryUnicodeReply)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.RequestContextMenu

[Параметры, результат и все сценарии](RU-API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Параметры, результат и все сценарии](RU-API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
