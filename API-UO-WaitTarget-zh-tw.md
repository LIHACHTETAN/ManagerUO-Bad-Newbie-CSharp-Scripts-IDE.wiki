# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將 serial 放入下一個 target 請求的佇列中，或使用篩選器選擇目標。

## 完整語法

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## 參數

- `target` — 直接設定正解析的 serial/alias，忽略其他參數。 0或-1啟用搜尋；另一個數字 sentinel 取消下一個目標。
- `type` — 可選配graphic/type或型面罩；-1 無限制。 ResolveType/ParseTypeMask 允許命名型別。
- `color` — 可選hue：-1或0xFFFF，無限制。
- `distance` — 可選的單元內最大距離；預設GetFindDistance。根據搜尋設定解析 ResolveCompactDistance 允許特殊值。
- `notoriety` — 選購編號/遮罩 notoriety。非空遮罩將候選者限制為 Mobile；如果沒有它，則考慮 mobiles 和 world items。
- `nearest` — 可選Boolean，預設TRUE：按距離排序，然後serial。
- `maxZ` — 可選最大abs(Z-selfZ)，預設GetFindVertical。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 搜尋時，排除self、serial=0、常規ignore list和選定的命名type過濾器；重複項被刪除。直接正serial不會通過這些過濾器。
- 搜尋僅讀取載入的物件。沒有匹配/無效的 sentinel - 訊息和 CancelNextTarget。成功的選擇呼叫 WaitTargetObject 並更新 TicksTarget。 WaitTarget本身不使用該物品，不開啟target也不等待伺服器處理。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. CompactWaitTarget

將 serial 放入下一個 target 請求的佇列中，或使用篩選器選擇目標。

搜尋時，排除self、serial=0、常規ignore list和選定的命名type過濾器；重複項被刪除。直接正serial不會通過這些過濾器。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

搜尋時，排除self、serial=0、常規ignore list和選定的命名type過濾器；重複項被刪除。直接正serial不會通過這些過濾器。

搜尋僅讀取載入的物件。沒有匹配/無效的 sentinel - 訊息和 CancelNextTarget。成功的選擇呼叫 WaitTargetObject 並更新 TicksTarget。 WaitTarget本身不使用該物品，不開啟target也不等待伺服器處理。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

搜尋僅讀取載入的物件。沒有匹配/無效的 sentinel - 訊息和 CancelNextTarget。成功的選擇呼叫 WaitTargetObject 並更新 TicksTarget。 WaitTarget本身不使用該物品，不開啟target也不等待伺服器處理。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObject`.

搜尋僅讀取載入的物件。沒有匹配/無效的 sentinel - 訊息和 CancelNextTarget。成功的選擇呼叫 WaitTargetObject 並更新 TicksTarget。 WaitTarget本身不使用該物品，不開啟target也不等待伺服器處理。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將 serial 放入下一個 target 請求的佇列中，或使用篩選器選擇目標。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 將 serial 放入下一個 target 請求的佇列中，或使用篩選器選擇目標。

    # 將 serial 放入下一個 target 請求的佇列中，或使用篩選器選擇目標。
    UO.WaitTarget("self")
End Sub
```

**參數與執行說明:**

- 將 serial 放入下一個 target 請求的佇列中，或使用篩選器選擇目標。

### 顯式選項

```vb
# 顯式選項
#
# 將 serial 放入下一個 target 請求的佇列中，或使用篩選器選擇目標。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 搜尋時，排除self、serial=0、常規ignore list和選定的命名type過濾器；
    # 重複項被刪除。直接正值 serial 不會通過這些濾波器。

    # 搜尋時，排除self、serial=0、常規ignore list和選定的命名type過濾器；重複項被刪除。直接正serial不會通過這些過濾器。
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**參數與執行說明:**

- 搜尋時，排除self、serial=0、常規ignore list和選定的命名type過濾器；重複項被刪除。直接正serial不會通過這些過濾器。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將 serial 放入下一個 target 請求的佇列中，或使用篩選器選擇目標。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 搜尋僅讀取載入的物件。沒有匹配/無效 sentinel - 訊息和
    # CancelNextTarget。成功的選擇呼叫 WaitTargetObject 並更新 TicksTarget。他自己
    # WaitTarget不使用該物品，不開啟target，也不等待伺服器處理。

    # 搜尋僅讀取載入的物件。沒有匹配/無效的 sentinel - 訊息和 CancelNextTarget。成功的選擇呼叫 WaitTargetObject 並更新 TicksTarget。 WaitTarget本身不使用該物品，不開啟target也不等待伺服器處理。
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**參數與執行說明:**

- 搜尋僅讀取載入的物件。沒有匹配/無效的 sentinel - 訊息和 CancelNextTarget。成功的選擇呼叫 WaitTargetObject 並更新 TicksTarget。 WaitTarget本身不使用該物品，不開啟target也不等待伺服器處理。

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
