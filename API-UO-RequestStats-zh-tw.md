# UO.RequestStats

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 serial 請求 status 字元。

## 完整語法

```text
UO.RequestStats(ObjID:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- RequestStats 呼叫 RequestMobileStatus(_world、serial、true)。呼叫不會返回特徵數組，也不會等待回應；GetHP/GetStr 之後讀取本地模型。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

透過 serial 請求 status 字元。

RequestStats 呼叫 RequestMobileStatus(_world、serial、true)。呼叫不會返回特徵數組，也不會等待回應；GetHP/GetStr 之後讀取本地模型。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. RequestStats

RequestStats 呼叫 RequestMobileStatus(_world、serial、true)。呼叫不會返回特徵數組，也不會等待回應；GetHP/GetStr 之後讀取本地模型。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequestStats`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 透過 serial 請求 status 字元。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 透過 serial 請求 status 字元。

    # 透過 serial 請求 status 字元。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**參數與執行說明:**

- 透過 serial 請求 status 字元。

### 顯式選項

```vb
# 顯式選項
#
# 透過 serial 請求 status 字元。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # RequestStats 呼叫 RequestMobileStatus(_world、serial、true)。呼叫不回傳數組
    # 特徵並且不期望得到答案；GetHP/GetStr 之後讀取本地模型。

    # RequestStats 呼叫 RequestMobileStatus(_world、serial、true)。呼叫不會返回特徵數組，也不會等待回應；GetHP/GetStr 之後讀取本地模型。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**參數與執行說明:**

- RequestStats 呼叫 RequestMobileStatus(_world、serial、true)。呼叫不會返回特徵數組，也不會等待回應；GetHP/GetStr 之後讀取本地模型。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 透過 serial 請求 status 字元。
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
        UO.RequestStats(id)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-RequestStats) · [en](API-UO-RequestStats-en) · [uk](API-UO-RequestStats-uk) · [de](API-UO-RequestStats-de) · [fr](API-UO-RequestStats-fr) · [it](API-UO-RequestStats-it) · [es](API-UO-RequestStats-es) · [zh-tw](API-UO-RequestStats-zh-tw) · [ja](API-UO-RequestStats-ja) · [ko](API-UO-RequestStats-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
