[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# 메뉴 및 상황에 맞는 메뉴

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

이전 메뉴, 상황에 맞는 메뉴 및 텍스트 입력. 이는 별도의 메커니즘입니다. 원하는 메뉴의 답변에서 항목 번호를 가져옵니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| AutoMenu | [UO.AutoMenu](KO-API-UO-AutoMenu) |
| WaitMenu | [UO.WaitMenu](KO-API-UO-WaitMenu) |
| Menu Hooks | [UO.MenuHookPresent](KO-API-UO-MenuHookPresent) · [UO.CancelAllMenuHooks](KO-API-UO-CancelAllMenuHooks) |
| 메뉴 항목 | [UO.GetMenuItems](KO-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](KO-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](KO-API-UO-GetLastMenuItems) |
| CancelMenu | [UO.CancelMenu](KO-API-UO-CancelMenu) |
| Context Menu | [UO.GetContextMenu](KO-API-UO-GetContextMenu) · [UO.ClearContextMenu](KO-API-UO-ClearContextMenu) |
| RequestContextMenu | [UO.RequestContextMenu](KO-API-UO-RequestContextMenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](KO-API-UO-SetContextMenuHook) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 메뉴

[UO.AutoMenu](KO-API-UO-AutoMenu) · [UO.WaitMenu](KO-API-UO-WaitMenu) · [UO.GetMenuItems](KO-API-UO-GetMenuItems) · [UO.GetMenuItemsEx](KO-API-UO-GetMenuItemsEx) · [UO.GetLastMenuItems](KO-API-UO-GetLastMenuItems) · [UO.MenuHookPresent](KO-API-UO-MenuHookPresent) · [UO.MenuPresent](KO-API-UO-MenuPresent) · [UO.CancelAllMenuHooks](KO-API-UO-CancelAllMenuHooks) · [UO.CancelMenu](KO-API-UO-CancelMenu) · [UO.CloseMenu](KO-API-UO-CloseMenu) · [UO.WaitingForMenu](KO-API-UO-WaitingForMenu) · [UO.WaitingMenu](KO-API-UO-WaitingMenu)

### 상황에 맞는 메뉴

[UO.GetContextMenu](KO-API-UO-GetContextMenu) · [UO.RequestContextMenu](KO-API-UO-RequestContextMenu) · [UO.SetContextMenuHook](KO-API-UO-SetContextMenuHook) · [UO.ClearContextMenu](KO-API-UO-ClearContextMenu)

### 텍스트 입력

[UO.WaitTextEntry](KO-API-UO-WaitTextEntry) · [UO.ConsoleEntryReply](KO-API-UO-ConsoleEntryReply) · [UO.ConsoleEntryUnicodeReply](KO-API-UO-ConsoleEntryUnicodeReply)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.RequestContextMenu

[매개변수, 결과 및 모든 시나리오](KO-API-UO-RequestContextMenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[매개변수, 결과 및 모든 시나리오](KO-API-UO-WaitMenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```
