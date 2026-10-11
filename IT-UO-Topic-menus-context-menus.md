[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Menu e menu contestuali

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Vecchi menu, menu contestuali e immissione di testo. Questi sono meccanismi separati; prendere il numero della voce dalla risposta del menù desiderato.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| AutoMenu | [UO.AutoMenu](IT-API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](IT-API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](IT-API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](IT-API-UO-CancelAllMenuHooks) |
| Voci di menu | [UO.GetMenuItems](IT-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](IT-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](IT-API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](IT-API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](IT-API-UO-GetContextMenu) · [UO.ClearContextMenu](IT-API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](IT-API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](IT-API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Menù

[UO.AutoMenu](IT-API-UO-AutoMenu) · [UO.WaitMenu](IT-API-UO-WaitMenu) · [UO.GetMenuItems](IT-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](IT-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](IT-API-UO-GetLastMenuItems) · [UO.MenuHookPresent](IT-API-UO-MenuHookPresent) · [UO.MenuPresent](IT-API-UO-MenuPresent) · [UO.CancelAllMenuHooks](IT-API-UO-CancelAllMenuHooks) · [UO.CancelMenu](IT-API-UO-CancelMenu) · [UO.CloseMenu](IT-API-UO-CloseMenu) · [UO.WaitingForMenu](IT-API-UO-WaitingForMenu) · [UO.WaitingMenu](IT-API-UO-WaitingMenu)

### Menù contestuale

[UO.GetContextMenu](IT-API-UO-GetContextMenu) · [UO.RequestContextMenu](IT-API-UO-RequestContextMenu) · [UO.SetContextMenuHook](IT-API-UO-SetContextMenuHook) · [UO.ClearContextMenu](IT-API-UO-ClearContextMenu)

### Inserimento di testo

[UO.WaitTextEntry](IT-API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](IT-API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](IT-API-UO-ConsoleEntryUnicodeReply)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.RequestContextMenu

[Parametri, risultato e tutti gli scenari](IT-API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Parametri, risultato e tutti gli scenari](IT-API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
