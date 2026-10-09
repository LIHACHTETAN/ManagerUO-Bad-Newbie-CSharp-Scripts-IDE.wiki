# UO.GetMultiAllParts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取一棟房屋的某個組成部分的記錄。

## 完整語法

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```

## 參數

- `MultiID` — Serial/ID 具體對象： Integer, 小數/hex-字串或設定別名 self, backpack, lasttarget, lastobject 或姓名 AddObject。這不是 graphic/type。一定有 ID 忙碌的房子在 HouseManager.

## 傳回值

Array<Array<Integer>>。每行包含 9 字段：[0] graphic/type 成分， [1] hue, [2] 全球的 X, [3] 全球的 Y, [4] 全球的 Z, [5] multiOffsetX - 抵消 X 從 multi, [6] multiOffsetY - 抵消 Y, [7] multiOffsetZ - 抵消 Z, [8] multiSerial — serial 房屋。無組件 - 空 Array. Graphic 不是 ID;各個靜態元件在這裡沒有自己的 serial.

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- Array 是一個數組，索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。
- 傳回已知的未刪除組件 HouseManager。單獨的靜態卡片和 land 不包含在此清單中。行是一個快照；不承諾固定順序或按 Z 排序。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

讀取一棟房屋的某個組成部分的記錄。此階段稱為`GetMultiAllParts`。讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。 Array 是一個數組，索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。傳回已知的、未刪除的 HouseManager 元件。單獨的靜態卡片和 land 不包含在此清單中。行是一個快照；不承諾固定順序或按 Z 排序。

```csharp
case "getmultiallparts":
                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetMultiAllParts

`GetMultiAllParts` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>
        {
            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))
                return Array.Empty<int[]>();

            return house.Components
                .Where(component => component != null && !component.IsDestroyed)
                .Select(component => new[]
                {
                    (int)component.Graphic,
                    (int)component.Hue,
                    (int)component.X,
                    (int)component.Y,
                    (int)component.Z,
                    component.MultiOffsetX,
                    component.MultiOffsetY,
                    component.MultiOffsetZ,
                    multiId
                })
                .ToArray();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetMultiAllParts`.

外部命令總結： Array<Array<Integer>>。每行包含 9 字段：[0] graphic/type 成分， [1] hue, [2] 全球的 X, [3] 全球的 Y, [4] 全球的 Z, [5] multiOffsetX - 抵消 X 從 multi, [6] multiOffsetY - 抵消 Y, [7] multiOffsetZ - 抵消 Z, [8] multiSerial — serial 房屋。無組件 - 空 Array. Graphic 不是 ID;各個靜態元件在這裡沒有自己的 serial.


## 範例

### 計數組件

```vb
# 計數組件
#
# 讀取一棟房屋的某個組成部分的記錄。
#
# Array<Array<Integer>>。每行包含 9 字段：[0] graphic/type 成分， [1] hue, [2] 全球的 X, [3] 全球的 Y, [4] 全球的 Z,
# [5] multiOffsetX - 抵消 X 從 multi, [6] multiOffsetY - 抵消 Y, [7] multiOffsetZ - 抵消 Z, [8]
# multiSerial — serial 房屋。無組件 - 空 Array. Graphic 不是 ID;各個靜態元件在這裡沒有自己的 serial.

SUB Main()
    # 首先，選擇一個有負載的房子。
    # 長度是組件的數量，而不是組件的高度或房屋的數量。

    # 首先，選擇一個有負載的房子。
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**參數與執行說明:**

- 首先，選擇一個有負載的房子。
- 長度是組件的數量，而不是組件的高度或房屋的數量。

### 讀取graphic和第一個元件的位置

```vb
# 讀取graphic和第一個元件的位置
#
# 讀取一棟房屋的某個組成部分的記錄。
#
# Array<Array<Integer>>。每行包含 9 字段：[0] graphic/type 成分， [1] hue, [2] 全球的 X, [3] 全球的 Y, [4] 全球的 Z,
# [5] multiOffsetX - 抵消 X 從 multi, [6] multiOffsetY - 抵消 Y, [7] multiOffsetZ - 抵消 Z, [8]
# multiSerial — serial 房屋。無組件 - 空 Array. Graphic 不是 ID;各個靜態元件在這裡沒有自己的 serial.

SUB Main()
    # parts[0] 是陣列的第一行。她的[0] - type，[2]/[3]/[4] - 世界X/Y/Z。
    # 索引 [5]/[6]/[7] 包含相對偏移量。

    # parts[0] 是陣列的第一行。她的[0] - type，[2]/[3]/[4] - 世界X/Y/Z。
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    IF GetArrayLength(parts) > 0 THEN
        VAR part = parts[0]
        UO.Print('Type: 0x' + Hex(part[0]))
        UO.Print(STR(part[2]) + ',' + STR(part[3]) + ',' + STR(part[4]))
    END IF
END SUB
```

**參數與執行說明:**

- parts[0] 是陣列的第一行。她的[0] - type，[2]/[3]/[4] - 世界X/Y/Z。
- 索引 [5]/[6]/[7] 包含相對偏移量。

### 繞過組件並推斷所有者

```vb
# 繞過組件並推斷所有者
#
# 讀取一棟房屋的某個組成部分的記錄。
#
# Array<Array<Integer>>。每行包含 9 字段：[0] graphic/type 成分， [1] hue, [2] 全球的 X, [3] 全球的 Y, [4] 全球的 Z,
# [5] multiOffsetX - 抵消 X 從 multi, [6] multiOffsetY - 抵消 Y, [7] multiOffsetZ - 抵消 Z, [8]
# multiSerial — serial 房屋。無組件 - 空 Array. Graphic 不是 ID;各個靜態元件在這裡沒有自己的 serial.

SUB Main()
    # [8] - serial在家，[7] - 偏移Z元件。
    # 不要將 part[0] 傳遞給在家中期望 serial 的命令：這是單獨組件的 graphic。

    # [8] - serial在家，[7] - 偏移Z元件。
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    VAR i = 0
    WHILE i < GetArrayLength(parts)
        VAR part = parts[i]
        UO.Print('Multi: 0x' + Hex(part[8]) + ', offset Z: ' + STR(part[7]))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- [8] - serial在家，[7] - 偏移Z元件。
- 不要將 part[0] 傳遞給在家中期望 serial 的命令：這是單獨組件的 graphic。

---

[ru](API-UO-GetMultiAllParts) · [en](API-UO-GetMultiAllParts-en) · [uk](API-UO-GetMultiAllParts-uk) · [de](API-UO-GetMultiAllParts-de) · [fr](API-UO-GetMultiAllParts-fr) · [it](API-UO-GetMultiAllParts-it) · [es](API-UO-GetMultiAllParts-es) · [zh-tw](API-UO-GetMultiAllParts-zh-tw) · [ja](API-UO-GetMultiAllParts-ja) · [ko](API-UO-GetMultiAllParts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
