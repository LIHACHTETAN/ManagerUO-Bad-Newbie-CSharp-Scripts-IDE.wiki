[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# メニューとコンテキスト メニュー

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

古いメニュー、コンテキスト メニュー、テキスト入力。これらは別個のメカニズムです。ご希望のメニューの回答から商品番号を取得します。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| AutoMenu | [UO.AutoMenu](JA-API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](JA-API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](JA-API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](JA-API-UO-CancelAllMenuHooks) |
|メニュー項目 | [UO.GetMenuItems](JA-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](JA-API-UO-GetMenuItemsEx) ​​· [UO.GetLastMenuItems](JA-API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](JA-API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](JA-API-UO-GetContextMenu) · [UO.ClearContextMenu](JA-API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](JA-API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](JA-API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### メニュー

[UO.AutoMenu](JA-API-UO-AutoMenu) · [UO.WaitMenu](JA-API-UO-WaitMenu) · [UO.GetMenuItems](JA-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](JA-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](JA-API-UO-GetLastMenuItems) · [UO.MenuHookPresent](JA-API-UO-MenuHookPresent) · [UO.MenuPresent](JA-API-UO-MenuPresent) · [UO.CancelAllMenuHooks](JA-API-UO-CancelAllMenuHooks) · [UO.CancelMenu](JA-API-UO-CancelMenu) · [UO.CloseMenu](JA-API-UO-CloseMenu) · [UO.WaitingForMenu](JA-API-UO-WaitingForMenu) · [UO.WaitingMenu](JA-API-UO-WaitingMenu)

### コンテキストメニュー

[UO.GetContextMenu](JA-API-UO-GetContextMenu) · [UO.RequestContextMenu](JA-API-UO-RequestContextMenu) · [UO.SetContextMenuHook](JA-API-UO-SetContextMenuHook) · [UO.ClearContextMenu](JA-API-UO-ClearContextMenu)

### テキスト入力

[UO.WaitTextEntry](JA-API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](JA-API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](JA-API-UO-ConsoleEntryUnicodeReply)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.RequestContextMenu

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
