# UO.UpdateObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求更新已載入的物件。

## 完整語法

```text
UO.UpdateObject(id:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 對於 Mobile，呼叫 RequestMobileStatus(..., true)，對於 Item - SingleClick。如果 serial 不在兩個本機表中，則不執行任何操作。這不是下載未知物件或確認更新。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. UpdateObject

請求更新已載入的物件。

對於 Mobile，呼叫 RequestMobileStatus(..., true)，對於 Item - SingleClick。如果 serial 不在兩個本機表中，則不執行任何操作。這不是下載未知物件或確認更新。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UpdateObject`.

#### 2. UpdateObject

對於 Mobile，呼叫 RequestMobileStatus(..., true)，對於 Item - SingleClick。如果 serial 不在兩個本機表中，則不執行任何操作。這不是下載未知物件或確認更新。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UpdateObject`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求更新已載入的物件。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求更新已載入的物件。

    # 請求更新已載入的物件。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**參數與執行說明:**

- 請求更新已載入的物件。

### 顯式選項

```vb
# 顯式選項
#
# 請求更新已載入的物件。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 對於 Mobile，呼叫 RequestMobileStatus(..., true)，對於 Item - SingleClick。如果serial
    # 兩個本地表中都不存在，則不執行任何操作。這不是載入未知對象並且
    # 沒有更新確認。

    # 對於 Mobile，呼叫 RequestMobileStatus(..., true)，對於 Item - SingleClick。如果 serial 不在兩個本機表中，則不執行任何操作。這不是下載未知物件或確認更新。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**參數與執行說明:**

- 對於 Mobile，呼叫 RequestMobileStatus(..., true)，對於 Item - SingleClick。如果 serial 不在兩個本機表中，則不執行任何操作。這不是下載未知物件或確認更新。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求更新已載入的物件。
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
        UO.UpdateObject(id)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-UpdateObject) · [en](API-UO-UpdateObject-en) · [uk](API-UO-UpdateObject-uk) · [de](API-UO-UpdateObject-de) · [fr](API-UO-UpdateObject-fr) · [it](API-UO-UpdateObject-it) · [es](API-UO-UpdateObject-es) · [zh-tw](API-UO-UpdateObject-zh-tw) · [ja](API-UO-UpdateObject-ja) · [ko](API-UO-UpdateObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
