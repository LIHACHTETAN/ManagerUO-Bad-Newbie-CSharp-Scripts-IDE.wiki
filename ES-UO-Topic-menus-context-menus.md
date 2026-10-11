[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Menús y menús contextuales

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Menús antiguos, menús contextuales y entrada de texto. Estos son mecanismos separados; tome el número de elemento de la respuesta del menú deseado.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| AutoMenu | [UO.AutoMenu](ES-API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](ES-API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](ES-API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](ES-API-UO-CancelAllMenuHooks) |
| Elementos del menú | [UO.GetMenuItems](ES-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](ES-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](ES-API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](ES-API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](ES-API-UO-GetContextMenu) · [UO.ClearContextMenu](ES-API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](ES-API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](ES-API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Menús

[UO.AutoMenu](ES-API-UO-AutoMenu) · [UO.WaitMenu](ES-API-UO-WaitMenu) · [UO.GetMenuItems](ES-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](ES-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](ES-API-UO-GetLastMenuItems) · [UO.MenuHookPresent](ES-API-UO-MenuHookPresent) · [UO.MenuPresent](ES-API-UO-MenuPresent) · [UO.CancelAllMenuHooks](ES-API-UO-CancelAllMenuHooks) · [UO.CancelMenu](ES-API-UO-CancelMenu) · [UO.CloseMenu](ES-API-UO-CloseMenu) · [UO.WaitingForMenu](ES-API-UO-WaitingForMenu) · [UO.WaitingMenu](ES-API-UO-WaitingMenu)

### Menú contextual

[UO.GetContextMenu](ES-API-UO-GetContextMenu) · [UO.RequestContextMenu](ES-API-UO-RequestContextMenu) · [UO.SetContextMenuHook](ES-API-UO-SetContextMenuHook) · [UO.ClearContextMenu](ES-API-UO-ClearContextMenu)

### Entrada de texto

[UO.WaitTextEntry](ES-API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](ES-API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](ES-API-UO-ConsoleEntryUnicodeReply)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.RequestContextMenu

[Parámetros, resultado y todos los escenarios](ES-API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Parámetros, resultado y todos los escenarios](ES-API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
