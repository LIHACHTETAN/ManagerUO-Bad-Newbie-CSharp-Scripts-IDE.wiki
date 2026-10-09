# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 WaitTargetObject/WaitTargetTile 及其呼叫 shell 讀取目標的上次設定時間戳記。

## 完整語法

```text
UO.TicksTarget() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer — UO.Timer 在準備時的值，距離 runtime 啟動後的十分之一秒內。在第一個這樣的準備之前 - 0。這是一個標記，不是等待時間，不是毫秒，也不是 ID 目標。

## 行為

- 立即數 TargetToObject/TargetToTile/TargetToXYZ 不准備佇列，也不更新此標記。
- 有些搜尋指令直接透過 bridge 給出答案； TicksTarget 不是 target 任何變化的通用時間。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. TicksTarget

透過 WaitTargetObject/WaitTargetTile 及其呼叫 shell 讀取目標的上次設定時間戳記。

報名表：
```text
UO.TicksTarget() -> Integer
```

立即TargetToObject/TargetToTile/TargetToXYZ不準備佇列並且不更新該標記。

測試片段C#：
```csharp
public int TicksTarget() => ticksTarget;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `TicksTarget`.

Integer — UO.Timer 在準備時的值，距離 runtime 啟動後的十分之一秒內。在第一個這樣的準備之前 - 0。這是一個標記，不是等待時間，不是毫秒，也不是 ID 目標。


## 範例

### 記住準備的那一刻

```vb
# 記住準備的那一刻
#
# 透過WaitTargetObject/WaitTargetTile讀取目標上次準備的時間戳及其
# 呼叫貝殼。
#
# Integer — UO.Timer 在準備時的值，距離 runtime 啟動後的十分之一秒內。
# 在第一個這樣的準備之前 - 0。這是一個標記，不是超時，不是毫秒，也不是 ID
# 目標。

SUB Main()
    # 沒有爭論；WaitTargetSelf 更新高程。
    # stamp 以十分之一秒為單位測量。

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**參數與執行說明:**

- 沒有爭論；WaitTargetSelf 更新高程。
- stamp 以十分之一秒為單位測量。

### 計算經過的時間

```vb
# 計算經過的時間
#
# 透過WaitTargetObject/WaitTargetTile讀取目標上次準備的時間戳及其
# 呼叫貝殼。
#
# Integer — UO.Timer 在準備時的值，距離 runtime 啟動後的十分之一秒內。
# 在第一個這樣的準備之前 - 0。這是一個標記，不是超時，不是毫秒，也不是 ID
# 目標。

SUB Main()
    # WAIT=250 毫秒。
    # 由於elapsed標記的離散性，通常是2或3，而不是250。

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**參數與執行說明:**

- WAIT=250 毫秒。
- 由於elapsed標記的離散性，通常是2或3，而不是250。

### 確保數位 serial 的時間相同

```vb
# 確保數位 serial 的時間相同
#
# 透過WaitTargetObject/WaitTargetTile讀取目標上次準備的時間戳及其
# 呼叫貝殼。
#
# Integer — UO.Timer 在準備時的值，距離 runtime 啟動後的十分之一秒內。
# 在第一個這樣的準備之前 - 0。這是一個標記，不是超時，不是毫秒，也不是 ID
# 目標。

SUB Main()
    # 你的角色的 selfId - Integer serial。
    # 數字形式與字串形式一樣更新標記； TicksTarget沒有參數。

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**參數與執行說明:**

- 你的角色的 selfId - Integer serial。
- 數字形式與字串形式一樣更新標記； TicksTarget沒有參數。

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
