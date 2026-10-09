# UO.WaitTargetGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在 graphic/hue 處搜尋項目並將其放入下一個目標的佇列中。

## 完整語法

```text
UO.WaitTargetGround(type:Any) -> Unit
UO.WaitTargetGround(type:Any, color:Any) -> Unit
```

## 參數

- `type` — Graphic/type Integer、hex-字串或安裝命名為type。這不是 serial 商品。
- `color` — 可選配Integer、hue；預設情況下 -1 是任何顏色。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 區域：ground/container selector 1 無遞歸搜尋。 Bridge.FindType 回傳找到的serial；當serial>0時稱為bridge.WaitTargetObject。這些方法不會直接更新runtime TicksTarget。
- 沒有項目 - 訊息和 CancelNextTarget。搜尋可能會變成一般FindItem/FoundItems；該團隊不會使用找到的物品，也不會等待cursor。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitTargetGround

在 graphic/hue 處搜尋項目並將其放入下一個目標的佇列中。

區域：ground/container selector 1 無遞歸搜尋。 Bridge.FindType 回傳找到的serial；當serial>0時稱為bridge.WaitTargetObject。這些方法不會直接更新runtime TicksTarget。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetGround`.

#### 2. FindType

區域：ground/container selector 1 無遞歸搜尋。 Bridge.FindType 回傳找到的serial；當serial>0時稱為bridge.WaitTargetObject。這些方法不會直接更新runtime TicksTarget。

沒有項目 - 訊息和 CancelNextTarget。搜尋可能會變成一般FindItem/FoundItems；該團隊不會使用找到的物品，也不會等待cursor。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `FindType`.

#### 3. WaitTargetObject

沒有項目 - 訊息和 CancelNextTarget。搜尋可能會變成一般FindItem/FoundItems；該團隊不會使用找到的物品，也不會等待cursor。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

沒有項目 - 訊息和 CancelNextTarget。搜尋可能會變成一般FindItem/FoundItems；該團隊不會使用找到的物品，也不會等待cursor。


## 範例

### 直接來電

```vb
# 直接來電
#
# 在 graphic/hue 處搜尋項目並將其放入下一個目標的佇列中。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在 graphic/hue 處搜尋項目並將其放入下一個目標的佇列中。

    # 在 graphic/hue 處搜尋項目並將其放入下一個目標的佇列中。
    UO.WaitTargetGround("0x0E21")
End Sub
```

**參數與執行說明:**

- 在 graphic/hue 處搜尋項目並將其放入下一個目標的佇列中。

### 顯式選項

```vb
# 顯式選項
#
# 在 graphic/hue 處搜尋項目並將其放入下一個目標的佇列中。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 區域：ground/container selector 1 無遞歸搜尋。 Bridge.FindType 返回
    # 找到serial；當serial>0時稱為bridge.WaitTargetObject。這些方法並不直接
    # 更新runtime TicksTarget。

    # 區域：ground/container selector 1 無遞歸搜尋。 Bridge.FindType 回傳找到的serial；當serial>0時稱為bridge.WaitTargetObject。這些方法不會直接更新runtime TicksTarget。
    UO.WaitTargetGround("0x0E21", -1)
End Sub
```

**參數與執行說明:**

- 區域：ground/container selector 1 無遞歸搜尋。 Bridge.FindType 回傳找到的serial；當serial>0時稱為bridge.WaitTargetObject。這些方法不會直接更新runtime TicksTarget。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 在 graphic/hue 處搜尋項目並將其放入下一個目標的佇列中。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 沒有項目 - 訊息和 CancelNextTarget。搜尋可能會變成一般FindItem/FoundItems；
    # 團隊不會使用找到的物品，也不會等待cursor。

    # 沒有項目 - 訊息和 CancelNextTarget。搜尋可能會變成一般FindItem/FoundItems；該團隊不會使用找到的物品，也不會等待cursor。
    UO.WaitTargetGround("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**參數與執行說明:**

- 沒有項目 - 訊息和 CancelNextTarget。搜尋可能會變成一般FindItem/FoundItems；該團隊不會使用找到的物品，也不會等待cursor。

---

[ru](API-UO-WaitTargetGround) · [en](API-UO-WaitTargetGround-en) · [uk](API-UO-WaitTargetGround-uk) · [de](API-UO-WaitTargetGround-de) · [fr](API-UO-WaitTargetGround-fr) · [it](API-UO-WaitTargetGround-it) · [es](API-UO-WaitTargetGround-es) · [zh-tw](API-UO-WaitTargetGround-zh-tw) · [ja](API-UO-WaitTargetGround-ja) · [ko](API-UO-WaitTargetGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
