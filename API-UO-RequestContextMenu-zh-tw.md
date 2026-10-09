# UO.RequestContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求物件的上下文選單。

## 完整語法

```text
UO.RequestContextMenu(ObjID:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge 呼叫 GameActions.OpenPopupMenu。答案單獨保存，讀GetContextMenu；此指令不選擇選單列。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

請求物件的上下文選單。

Bridge 呼叫 GameActions.OpenPopupMenu。答案單獨保存，讀GetContextMenu；此指令不選擇選單列。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. RequestContextMenu

Bridge 呼叫 GameActions.OpenPopupMenu。答案單獨保存，讀GetContextMenu；此指令不選擇選單列。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequestContextMenu`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求物件的上下文選單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求物件的上下文選單。

    # 請求物件的上下文選單。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**參數與執行說明:**

- 請求物件的上下文選單。

### 顯式選項

```vb
# 顯式選項
#
# 請求物件的上下文選單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 呼叫 GameActions.OpenPopupMenu。答案單獨保存並閱讀
    # GetContextMenu;此指令不選擇選單列。

    # Bridge 呼叫 GameActions.OpenPopupMenu。答案單獨保存，讀GetContextMenu；此指令不選擇選單列。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 呼叫 GameActions.OpenPopupMenu。答案單獨保存，讀GetContextMenu；此指令不選擇選單列。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求物件的上下文選單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists 只檢查本地物件載入
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-RequestContextMenu) · [en](API-UO-RequestContextMenu-en) · [uk](API-UO-RequestContextMenu-uk) · [de](API-UO-RequestContextMenu-de) · [fr](API-UO-RequestContextMenu-fr) · [it](API-UO-RequestContextMenu-it) · [es](API-UO-RequestContextMenu-es) · [zh-tw](API-UO-RequestContextMenu-zh-tw) · [ja](API-UO-RequestContextMenu-ja) · [ko](API-UO-RequestContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
