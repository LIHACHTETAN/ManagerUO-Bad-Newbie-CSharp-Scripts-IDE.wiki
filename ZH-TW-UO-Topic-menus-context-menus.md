[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# 選單和上下文選單

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

舊選單、上下文選單和文字輸入。這些是獨立的機制；從所需選單的答案中取得項目編號。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| AutoMenu | [UO.AutoMenu](ZH-TW-API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](ZH-TW-API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](ZH-TW-API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](ZH-TW-API-UO-CancelAllMenuHooks) |
| 選單項目 | [UO.GetMenuItems](ZH-TW-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](ZH-TW-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](ZH-TW-API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](ZH-TW-API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](ZH-TW-API-UO-GetContextMenu) · [UO.ClearContextMenu](ZH-TW-API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](ZH-TW-API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](ZH-TW-API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 選單

[UO.AutoMenu](ZH-TW-API-UO-AutoMenu) · [UO.WaitMenu](ZH-TW-API-UO-WaitMenu) · [UO.GetMenuItems](ZH-TW-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](ZH-TW-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](ZH-TW-API-UO-GetLastMenuItems) · [UO.MenuHookPresent](ZH-TW-API-UO-MenuHookPresent) · [UO.MenuPresent](ZH-TW-API-UO-MenuPresent) · [UO.CancelAllMenuHooks](ZH-TW-API-UO-CancelAllMenuHooks) · [UO.CancelMenu](ZH-TW-API-UO-CancelMenu) · [UO.CloseMenu](ZH-TW-API-UO-CloseMenu) · [UO.WaitingForMenu](ZH-TW-API-UO-WaitingForMenu) · [UO.WaitingMenu](ZH-TW-API-UO-WaitingMenu)

### 內容選單

[UO.GetContextMenu](ZH-TW-API-UO-GetContextMenu) · [UO.RequestContextMenu](ZH-TW-API-UO-RequestContextMenu) · [UO.SetContextMenuHook](ZH-TW-API-UO-SetContextMenuHook) · [UO.ClearContextMenu](ZH-TW-API-UO-ClearContextMenu)

### 文字輸入

[UO.WaitTextEntry](ZH-TW-API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](ZH-TW-API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](ZH-TW-API-UO-ConsoleEntryUnicodeReply)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.RequestContextMenu

[參數、結果及所有場景](ZH-TW-API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[參數、結果及所有場景](ZH-TW-API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
