# UO.IgnoreOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從正常忽略清單中刪除一個 serial。

## 完整語法

```text
UO.IgnoreOff(ObjID:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.Unignore 從 State.IgnoredSerials 中刪除 ID。其他serial和命名的AddIgnoreList過濾器不會被清除；物品並沒有從世界上消失。
- 搜尋過濾器的本機變更；資料包不發送。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

從正常忽略清單中刪除一個 serial。

Bridge.Unignore 從 State.IgnoredSerials 中刪除 ID。其他serial和命名的AddIgnoreList過濾器不會被清除；物品並沒有從世界上消失。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. Unignore

Bridge.Unignore 從 State.IgnoredSerials 中刪除 ID。其他serial和命名的AddIgnoreList過濾器不會被清除；物品並沒有從世界上消失。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Unignore`.

搜尋過濾器的本機變更；資料包不發送。


## 範例

### 直接來電

```vb
# 直接來電
#
# 從正常忽略清單中刪除一個 serial。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 從正常忽略清單中刪除一個 serial。

    # 從正常忽略清單中刪除一個 serial。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**參數與執行說明:**

- 從正常忽略清單中刪除一個 serial。

### 顯式選項

```vb
# 顯式選項
#
# 從正常忽略清單中刪除一個 serial。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge.Unignore 從 State.IgnoredSerials 中刪除 ID。其他 serial 和命名過濾器
    # AddIgnoreList不被清除；物品並沒有從世界上消失。

    # Bridge.Unignore 從 State.IgnoredSerials 中刪除 ID。其他serial和命名的AddIgnoreList過濾器不會被清除；物品並沒有從世界上消失。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**參數與執行說明:**

- Bridge.Unignore 從 State.IgnoredSerials 中刪除 ID。其他serial和命名的AddIgnoreList過濾器不會被清除；物品並沒有從世界上消失。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 從正常忽略清單中刪除一個 serial。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 搜尋過濾器的本機變更；資料包不發送。

    # 搜尋過濾器的本機變更；資料包不發送。
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists 只檢查本地物件載入
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**參數與執行說明:**

- 搜尋過濾器的本機變更；資料包不發送。

---

[ru](API-UO-IgnoreOff) · [en](API-UO-IgnoreOff-en) · [uk](API-UO-IgnoreOff-uk) · [de](API-UO-IgnoreOff-de) · [fr](API-UO-IgnoreOff-fr) · [it](API-UO-IgnoreOff-it) · [es](API-UO-IgnoreOff-es) · [zh-tw](API-UO-IgnoreOff-zh-tw) · [ja](API-UO-IgnoreOff-ja) · [ko](API-UO-IgnoreOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
