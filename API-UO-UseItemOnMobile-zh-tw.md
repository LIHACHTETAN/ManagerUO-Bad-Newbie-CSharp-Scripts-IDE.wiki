# UO.UseItemOnMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

準備角色的目標並使用該物品。

## 完整語法

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```

## 參數

- `ItemSerial` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `TargetSerial` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteClientApiCompatibility 先呼叫 bridge.WaitTargetObject(TargetSerial)，然後呼叫 bridge.UseObject(ItemSerial)。參數不交換。這些直接 bridge 呼叫不會更新 runtime TicksTarget/TicksUse。
- 不檢查目標/項目類型，也不等待 cursor。使用前準備好目標可以防止錯過快速到達的 target，但伺服器仍然會確定該操作的有效性。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

準備角色的目標並使用該物品。

ExecuteClientApiCompatibility 先呼叫 bridge.WaitTargetObject(TargetSerial)，然後呼叫 bridge.UseObject(ItemSerial)。參數不交換。這些直接 bridge 呼叫不會更新 runtime TicksTarget/TicksUse。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. WaitTargetObject

ExecuteClientApiCompatibility 先呼叫 bridge.WaitTargetObject(TargetSerial)，然後呼叫 bridge.UseObject(ItemSerial)。參數不交換。這些直接 bridge 呼叫不會更新 runtime TicksTarget/TicksUse。

不檢查目標/項目類型，也不等待 cursor。使用前準備好目標可以防止錯過快速到達的 target，但伺服器仍然會確定該操作的有效性。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

#### 3. UseObject

不檢查目標/項目類型，也不等待 cursor。使用前準備好目標可以防止錯過快速到達的 target，但伺服器仍然會確定該操作的有效性。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseObject`.

不檢查目標/項目類型，也不等待 cursor。使用前準備好目標可以防止錯過快速到達的 target，但伺服器仍然會確定該操作的有效性。


## 範例

### 直接來電

```vb
# 直接來電
#
# 準備角色的目標並使用該物品。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 準備角色的目標並使用該物品。

    # 準備角色的目標並使用該物品。
    UO.UseItemOnMobile("0x40001234", "self")
End Sub
```

**參數與執行說明:**

- 準備角色的目標並使用該物品。

### 顯式選項

```vb
# 顯式選項
#
# 準備角色的目標並使用該物品。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteClientApiCompatibility先呼叫bridge.WaitTargetObject(TargetSerial)，然後
    # bridge.UseObject(ItemSerial)。參數不交換。這些直接的 bridge 呼叫不是
    # 更新runtime TicksTarget/TicksUse。

    # ExecuteClientApiCompatibility 先呼叫 bridge.WaitTargetObject(TargetSerial)，然後呼叫 bridge.UseObject(ItemSerial)。參數不交換。這些直接 bridge 呼叫不會更新 runtime TicksTarget/TicksUse。
    Dim item = UO.GetSerial("lastobject")
    Dim mobile = UO.GetSerial("lasttarget")
    If UO.Exists(item) And UO.Exists(mobile) Then
        UO.UseItemOnMobile(item, mobile)
    End If
End Sub
```

**參數與執行說明:**

- ExecuteClientApiCompatibility 先呼叫 bridge.WaitTargetObject(TargetSerial)，然後呼叫 bridge.UseObject(ItemSerial)。參數不交換。這些直接 bridge 呼叫不會更新 runtime TicksTarget/TicksUse。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 準備角色的目標並使用該物品。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 不檢查目標/項目類型，也不等待 cursor。使用前準備目標
    # 阻止傳遞快速到達的 target，但伺服器仍然確定有效性
    # 行動。

    # 不檢查目標/項目類型，也不等待 cursor。使用前準備好目標可以防止錯過快速到達的 target，但伺服器仍然會確定該操作的有效性。
    Dim item = UO.GetSerial("lastobject")
    If UO.Exists(item) Then
        UO.UseItemOnMobile(item, "self")
        UO.Print(UO.Waiting())
    End If
End Sub
```

**參數與執行說明:**

- 不檢查目標/項目類型，也不等待 cursor。使用前準備好目標可以防止錯過快速到達的 target，但伺服器仍然會確定該操作的有效性。

---

[ru](API-UO-UseItemOnMobile) · [en](API-UO-UseItemOnMobile-en) · [uk](API-UO-UseItemOnMobile-uk) · [de](API-UO-UseItemOnMobile-de) · [fr](API-UO-UseItemOnMobile-fr) · [it](API-UO-UseItemOnMobile-it) · [es](API-UO-UseItemOnMobile-es) · [zh-tw](API-UO-UseItemOnMobile-zh-tw) · [ja](API-UO-UseItemOnMobile-ja) · [ko](API-UO-UseItemOnMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
