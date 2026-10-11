[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Menus et menus contextuels

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Anciens menus, menus contextuels et saisie de texte. Ce sont des mécanismes distincts ; prenez le numéro d’article de la réponse du menu souhaité.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| AutoMenu | [UO.AutoMenu](FR-API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](FR-API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](FR-API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](FR-API-UO-CancelAllMenuHooks) |
| Éléments de menu | [UO.GetMenuItems](FR-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](FR-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](FR-API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](FR-API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](FR-API-UO-GetContextMenu) · [UO.ClearContextMenu](FR-API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](FR-API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](FR-API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Menus

[UO.AutoMenu](FR-API-UO-AutoMenu) · [UO.WaitMenu](FR-API-UO-WaitMenu) · [UO.GetMenuItems](FR-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](FR-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](FR-API-UO-GetLastMenuItems) · [UO.MenuHookPresent](FR-API-UO-MenuHookPresent) · [UO.MenuPresent](FR-API-UO-MenuPresent) · [UO.CancelAllMenuHooks](FR-API-UO-CancelAllMenuHooks) · [UO.CancelMenu](FR-API-UO-CancelMenu) · [UO.CloseMenu](FR-API-UO-CloseMenu) · [UO.WaitingForMenu](FR-API-UO-WaitingForMenu) · [UO.WaitingMenu](FR-API-UO-WaitingMenu)

### Menu contextuel

[UO.GetContextMenu](FR-API-UO-GetContextMenu) · [UO.RequestContextMenu](FR-API-UO-RequestContextMenu) · [UO.SetContextMenuHook](FR-API-UO-SetContextMenuHook) · [UO.ClearContextMenu](FR-API-UO-ClearContextMenu)

### Saisie de texte

[UO.WaitTextEntry](FR-API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](FR-API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](FR-API-UO-ConsoleEntryUnicodeReply)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.RequestContextMenu

[Paramètres, résultat et tous les scénarios](FR-API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Paramètres, résultat et tous les scénarios](FR-API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
