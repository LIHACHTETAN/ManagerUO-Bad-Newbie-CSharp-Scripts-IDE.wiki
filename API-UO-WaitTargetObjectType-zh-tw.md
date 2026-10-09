# UO.WaitTargetObjectType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。

## 完整語法

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `type` — 第二項的Graphic/type，Integer/hex/命名為type。
- `color` — 可選hue第二科目；-1 預設為任意。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 允許第一個 serial 到 GetObject；第二個查找 FindType(type,color,1,-1,false)。如果兩者均為正，則呼叫 bridge.WaitTargetObject(first,second)。目標的順序保持不變。
- 如果至少有一個目標缺失/非積極 - 訊息和 CancelNextTarget，則兩個目標均未設定。該分支不更新 TicksTarget 且不使用該項目。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitTargetObjectType

準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。

允許第一個 serial 到 GetObject；第二個查找 FindType(type,color,1,-1,false)。如果兩者均為正，則呼叫 bridge.WaitTargetObject(first,second)。目標的順序保持不變。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetObjectType`.

#### 2. FindType

允許第一個 serial 到 GetObject；第二個查找 FindType(type,color,1,-1,false)。如果兩者均為正，則呼叫 bridge.WaitTargetObject(first,second)。目標的順序保持不變。

如果至少有一個目標缺失/非積極 - 訊息和 CancelNextTarget，則兩個目標均未設定。該分支不更新 TicksTarget 且不使用該項目。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `FindType`.

#### 3. WaitTargetObject

如果至少有一個目標缺失/非積極 - 訊息和 CancelNextTarget，則兩個目標均未設定。該分支不更新 TicksTarget 且不使用該項目。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitTargetObject`.

如果至少有一個目標缺失/非積極 - 訊息和 CancelNextTarget，則兩個目標均未設定。該分支不更新 TicksTarget 且不使用該項目。


## 範例

### 直接來電

```vb
# 直接來電
#
# 準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。

    # 準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。
    UO.WaitTargetObjectType("self", "0x0E21")
End Sub
```

**參數與執行說明:**

- 準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。

### 顯式選項

```vb
# 顯式選項
#
# 準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 允許第一個 serial 到 GetObject；第二個查找 FindType(type,color,1,-1,false)。如果兩者都
    # 正數，導致 bridge.WaitTargetObject(first,second)。目標的順序保持不變。

    # 允許第一個 serial 到 GetObject；第二個查找 FindType(type,color,1,-1,false)。如果兩者均為正，則呼叫 bridge.WaitTargetObject(first,second)。目標的順序保持不變。
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1)
End Sub
```

**參數與執行說明:**

- 允許第一個 serial 到 GetObject；第二個查找 FindType(type,color,1,-1,false)。如果兩者均為正，則呼叫 bridge.WaitTargetObject(first,second)。目標的順序保持不變。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 如果至少有一個目標缺失/非陽性 - 訊息和 CancelNextTarget，則兩個目標都不是
    # 被放置。該分支不更新 TicksTarget 且不使用該項目。

    # 如果至少有一個目標缺失/非積極 - 訊息和 CancelNextTarget，則兩個目標均未設定。該分支不更新 TicksTarget 且不使用該項目。
    UO.WaitTargetObjectType("self", "0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**參數與執行說明:**

- 如果至少有一個目標缺失/非積極 - 訊息和 CancelNextTarget，則兩個目標均未設定。該分支不更新 TicksTarget 且不使用該項目。

---

[ru](API-UO-WaitTargetObjectType) · [en](API-UO-WaitTargetObjectType-en) · [uk](API-UO-WaitTargetObjectType-uk) · [de](API-UO-WaitTargetObjectType-de) · [fr](API-UO-WaitTargetObjectType-fr) · [it](API-UO-WaitTargetObjectType-it) · [es](API-UO-WaitTargetObjectType-es) · [zh-tw](API-UO-WaitTargetObjectType-zh-tw) · [ja](API-UO-WaitTargetObjectType-ja) · [ko](API-UO-WaitTargetObjectType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
