# Menus & Context Menus

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Старые меню, контекстные меню и ввод текста. Это отдельные механизмы; номер пункта берите из ответа нужного меню.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| AutoMenu | [UO.AutoMenu](API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](API-UO-CancelAllMenuHooks) |
| Menu Items | [UO.GetMenuItems](API-UO-GetMenuItems) · [UO.GetMenuItemsEx](API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](API-UO-GetContextMenu) · [UO.ClearContextMenu](API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](API-UO-SetContextMenuHook) |


<a id="все-команды-темы"></a>
## Все команды темы


### Menus


[UO.AutoMenu](API-UO-AutoMenu) · [UO.WaitMenu](API-UO-WaitMenu) · [UO.GetMenuItems](API-UO-GetMenuItems) · [UO.GetMenuItemsEx](API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](API-UO-GetLastMenuItems) · [UO.MenuHookPresent](API-UO-MenuHookPresent) · [UO.MenuPresent](API-UO-MenuPresent) · [UO.CancelAllMenuHooks](API-UO-CancelAllMenuHooks) · [UO.CancelMenu](API-UO-CancelMenu) · [UO.CloseMenu](API-UO-CloseMenu) · [UO.WaitingForMenu](API-UO-WaitingForMenu) · [UO.WaitingMenu](API-UO-WaitingMenu)


### Context Menu


[UO.GetContextMenu](API-UO-GetContextMenu) · [UO.RequestContextMenu](API-UO-RequestContextMenu) · [UO.SetContextMenuHook](API-UO-SetContextMenuHook) · [UO.ClearContextMenu](API-UO-ClearContextMenu)


### Text Entry


[UO.WaitTextEntry](API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](API-UO-ConsoleEntryUnicodeReply)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.RequestContextMenu

[Полная карточка: параметры, возврат и разбор](API-UO-RequestContextMenu)

```vb
SUB Main()
    UO.RequestContextMenu(self)
END SUB
```

### UO.WaitMenu

[Полная карточка: параметры, возврат и разбор](API-UO-WaitMenu)

```vb
SUB Main()
    UO.WaitMenu(0, 0)
END SUB
```
