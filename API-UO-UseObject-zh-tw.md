# UO.UseObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

請求 serial 使用該物件。 Bridge 呼叫 GameActions.DoubleClick；未搜尋到 type 的項目。

## 完整語法

```text
UO.UseObject(ObjID:Any) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(id:String) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- GetObject 解析別名；未知名稱為 -1。呼叫runtime後，將TicksUse更新為UO.Timer的值；這是請求的時刻，而不是伺服器確認的時刻。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. UseObject

請求 serial 使用該物件。 Bridge 呼叫 GameActions.DoubleClick；未搜尋到 type 的項目。

GetObject 解析別名；未知名稱為 -1。呼叫runtime後，將TicksUse更新為UO.Timer的值；這是請求的時刻，而不是伺服器確認的時刻。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UseObject`.

#### 2. UseObject

GetObject 解析別名；未知名稱為 -1。呼叫runtime後，將TicksUse更新為UO.Timer的值；這是請求的時刻，而不是伺服器確認的時刻。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseObject`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 請求 serial 使用該物件。 Bridge 呼叫 GameActions.DoubleClick；主題
# 未搜尋 type。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 請求 serial 使用該物件。 Bridge 呼叫 GameActions.DoubleClick；主題
    # 未搜尋 type。

    # 請求 serial 使用該物件。 Bridge 呼叫 GameActions.DoubleClick；未搜尋到 type 的項目。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**參數與執行說明:**

- 請求 serial 使用該物件。 Bridge 呼叫 GameActions.DoubleClick；未搜尋到 type 的項目。

### 顯式選項

```vb
# 顯式選項
#
# 請求 serial 使用該物件。 Bridge 呼叫 GameActions.DoubleClick；主題
# 未搜尋 type。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # GetObject 解析別名；未知名稱為 -1。呼叫 runtime 後更新 TicksUse
    # 值UO.Timer；這是請求的時刻，而不是伺服器確認的時刻。

    # GetObject 解析別名；未知名稱為 -1。呼叫runtime後，將TicksUse更新為UO.Timer的值；這是請求的時刻，而不是伺服器確認的時刻。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**參數與執行說明:**

- GetObject 解析別名；未知名稱為 -1。呼叫runtime後，將TicksUse更新為UO.Timer的值；這是請求的時刻，而不是伺服器確認的時刻。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 請求 serial 使用該物件。 Bridge 呼叫 GameActions.DoubleClick；主題
# 未搜尋 type。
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
        UO.UseObject(id)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-UseObject) · [en](API-UO-UseObject-en) · [uk](API-UO-UseObject-uk) · [de](API-UO-UseObject-de) · [fr](API-UO-UseObject-fr) · [it](API-UO-UseObject-it) · [es](API-UO-UseObject-es) · [zh-tw](API-UO-UseObject-zh-tw) · [ja](API-UO-UseObject-ja) · [ko](API-UO-UseObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
