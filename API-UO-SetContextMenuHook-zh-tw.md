# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

註冊上下文選單項目的一次性選擇。

## 完整語法

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## 參數

- `MenuID` — Serial選單對象，轉換為uint；0 適合任何 serial。這不是 server gump ID。
- `EntryNumber` — 從 0 開始的項目索引；負值停用等待中的 context hook。 0..GetArrayLength(UO.GetContextMenu())-1.

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge將資料傳輸到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序正在等待現有的配對 context menu。
- 如果 SelectYokoItem 成功，則欄位清除為 0/-1。此 setter 不要求選單：單獨使用 RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

註冊上下文選單項目的一次性選擇。

Bridge將資料傳輸到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序正在等待現有的配對 context menu。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge將資料傳輸到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序正在等待現有的配對 context menu。

如果 SelectYokoItem 成功，則欄位清除為 0/-1。此 setter 不要求選單：單獨使用 RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetContextMenuHook`.

#### 3. SetContextMenuHook

如果 SelectYokoItem 成功，則欄位清除為 0/-1。此 setter 不要求選單：單獨使用 RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

如果 SelectYokoItem 成功，則欄位清除為 0/-1。此 setter 不要求選單：單獨使用 RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

專案來源: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 功能 `SetContextMenuHook`.

#### 4. ProcessMenuHooks

如果 SelectYokoItem 成功，則欄位清除為 0/-1。此 setter 不要求選單：單獨使用 RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 功能 `ProcessMenuHooks`.

如果 SelectYokoItem 成功，則欄位清除為 0/-1。此 setter 不要求選單：單獨使用 RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。


## 範例

### 直接來電

```vb
# 直接來電
#
# 註冊上下文選單項目的一次性選擇。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 註冊上下文選單項目的一次性選擇。

    # 註冊上下文選單項目的一次性選擇。
    UO.SetContextMenuHook(0, 0)
End Sub
```

**參數與執行說明:**

- 註冊上下文選單項目的一次性選擇。

### 顯式選項

```vb
# 顯式選項
#
# 註冊上下文選單項目的一次性選擇。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge將資料傳輸到_manager.SetContextMenuHook並儲存在其中
    # _contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序正在等待現有匹配
    # context menu.

    # Bridge將資料傳輸到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序正在等待現有的配對 context menu。
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**參數與執行說明:**

- Bridge將資料傳輸到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序正在等待現有的配對 context menu。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 註冊上下文選單項目的一次性選擇。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 如果 SelectYokoItem 成功，則欄位清除為 0/-1。此 setter 不要求選單：
    # 單獨使用RequestContextMenu。呼叫本身不會阻塞或確認伺服器
    # 行動。

    # 如果 SelectYokoItem 成功，則欄位清除為 0/-1。此 setter 不要求選單：單獨使用 RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**參數與執行說明:**

- 如果 SelectYokoItem 成功，則欄位清除為 0/-1。此 setter 不要求選單：單獨使用 RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
