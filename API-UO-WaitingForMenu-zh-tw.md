# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

server menu 所需出現次數有限。

## 完整語法

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## 參數

- `delay` — Integer timeout 以毫秒為單位，負數變成 0。即使使用 0 也會執行一項檢查。
- `delayValue` — Integer timeout 以毫秒為單位，負數變成 0。即使使用 0 也會執行一項檢查。
- `menuCount` — 可選出現次數，最少1；預設1。這不是菜單項目的數量。
- `menuCountValue` — 可選出現次數，最少1；預設1。這不是菜單項目的數量。
- `blockMenu` — 當滿足條件時，可選的非零數字關閉 menu； 0離開了他。
- `blockMenuValue` — 當滿足條件時，可選的非零數字關閉 menu； 0離開了他。
- `menuName` — 可選的精確標題，區分大小寫；空允許任何人。
- `menuNameValue` — 可選的精確標題，區分大小寫；空允許任何人。
- `skillOrSerial` — 可選的最後一個參數： TriggerWaitAction 可以先透過名稱或物體使用技能 serial。預設 0 - 沒有行動。

## 傳回值

Integer Boolean：1 - 至少注意到 menuCount 不同的外觀，並且最後一個具有所需的標題；0 - timeout。現有的菜單可以立即統計。

## 行為

- TriggerWaitAction讀取GetLastMenuIdentity後；新款identity增加了計數器。空的identity會重置前一個選單的內存，因此關閉/重新開啟後可以再次計數相同的選單。
- 僅使用新的 identity 檢查邊界 count。如果 和 匹配，blockMenu 關閉 menu。檢查 Wait 至 25 ms 之間；標頭由 Ordinal 檢查，而不是 substring。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitingForMenu

server menu 所需出現次數有限。

TriggerWaitAction讀取GetLastMenuIdentity後；新款identity增加了計數器。空的identity會重置前一個選單的內存，因此關閉/重新開啟後可以再次計數相同的選單。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitingForMenu`.

#### 2. TriggerWaitAction

TriggerWaitAction讀取GetLastMenuIdentity後；新款identity增加了計數器。空的identity會重置前一個選單的內存，因此關閉/重新開啟後可以再次計數相同的選單。

僅使用新的 identity 檢查邊界 count。如果 和 匹配，blockMenu 關閉 menu。檢查 Wait 至 25 ms 之間；標頭由 Ordinal 檢查，而不是 substring。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

僅使用新的 identity 檢查邊界 count。如果 和 匹配，blockMenu 關閉 menu。檢查 Wait 至 25 ms 之間；標頭由 Ordinal 檢查，而不是 substring。

僅使用新的 identity 檢查邊界 count。如果 和 匹配，blockMenu 關閉 menu。檢查 Wait 至 25 ms 之間；標頭由 Ordinal 檢查，而不是 substring。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

僅使用新的 identity 檢查邊界 count。如果 和 匹配，blockMenu 關閉 menu。檢查 Wait 至 25 ms 之間；標頭由 Ordinal 檢查，而不是 substring。

Integer Boolean：1 - 至少注意到 menuCount 不同的外觀，並且最後一個具有所需的標題；0 - timeout。現有的菜單可以立即統計。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLastMenuCaption`.

僅使用新的 identity 檢查邊界 count。如果 和 匹配，blockMenu 關閉 menu。檢查 Wait 至 25 ms 之間；標頭由 Ordinal 檢查，而不是 substring。


## 範例

### 直接來電

```vb
# 直接來電
#
# server menu 所需出現次數有限。
#
# Integer Boolean：1 - 注意到至少 menuCount 不同的外觀，最後一個具有所需的外觀
# 標題； 0 - timeout。現有的菜單可以立即統計。

Sub Main()
    # server menu 所需出現次數有限。

    # server menu 所需出現次數有限。
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**參數與執行說明:**

- server menu 所需出現次數有限。

### 顯式選項

```vb
# 顯式選項
#
# server menu 所需出現次數有限。
#
# Integer Boolean：1 - 注意到至少 menuCount 不同的外觀，最後一個具有所需的外觀
# 標題； 0 - timeout。現有的菜單可以立即統計。

Sub Main()
    # TriggerWaitAction讀取GetLastMenuIdentity後；新款identity增加了計數器。空
    # identity 重置前一個的記憶，因此關閉/重新打開後相同的選單可以
    # 再數一下。

    # TriggerWaitAction讀取GetLastMenuIdentity後；新款identity增加了計數器。空的identity會重置前一個選單的內存，因此關閉/重新開啟後可以再次計數相同的選單。
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**參數與執行說明:**

- TriggerWaitAction讀取GetLastMenuIdentity後；新款identity增加了計數器。空的identity會重置前一個選單的內存，因此關閉/重新開啟後可以再次計數相同的選單。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# server menu 所需出現次數有限。
#
# Integer Boolean：1 - 注意到至少 menuCount 不同的外觀，最後一個具有所需的外觀
# 標題； 0 - timeout。現有的菜單可以立即統計。

Sub Main()
    # 僅使用新的 identity 檢查邊界 count。如果匹配，blockMenu 關閉
    # menu。檢查 Wait 至 25 ms 之間；標頭由 Ordinal 檢查，而不是 substring。

    # 僅使用新的 identity 檢查邊界 count。如果 和 匹配，blockMenu 關閉 menu。檢查 Wait 至 25 ms 之間；標頭由 Ordinal 檢查，而不是 substring。
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**參數與執行說明:**

- 僅使用新的 identity 檢查邊界 count。如果 和 匹配，blockMenu 關閉 menu。檢查 Wait 至 25 ms 之間；標頭由 Ordinal 檢查，而不是 substring。

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
