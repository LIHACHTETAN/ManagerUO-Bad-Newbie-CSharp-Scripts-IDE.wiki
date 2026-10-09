# UO.GetFoundItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

建立上次常規搜尋的清單 ID 的副本。

## 完整語法

```text
UO.GetFoundItems() -> Any
```

## 參數

沒有參數。

## 傳回值

Array<Integer> 是一個單獨的陣列 serial/ID，按照上次搜尋的順序排列。如果沒有匹配項，則清空 Array。不含 graphic、hue 或 Amount。變更傳回的陣列不會編輯已儲存的搜尋清單。

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- Array 是一個數組，索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。
- 該數據屬於該腳本最後一次正常搜尋的數據。 FindType 與 1–5 參數、FindTypeEx、Count/CountEx/CountGround 取代結果。更改此快照不需要高級過濾字元命令。
- 沒有匹配項的新搜尋將重設 FindItem、FindCount 和 FindFullQuantity 並清除 GetFoundItems。單獨讀取結果不會觸發新的搜尋。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

建立上次常規搜尋的清單 ID 的副本。此階段稱為`GetFoundItems`。讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。 Array 是一個數組，其索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。該數據屬於該腳本最後一次正常搜尋的數據。 FindType 與 1–5 參數、FindTypeEx、Count/CountEx/CountGround 取代結果。更改此快照不需要高級過濾字元命令。沒有匹配項的新搜尋將重設 FindItem、FindCount 和 FindFullQuantity 並清除 GetFoundItems。單獨讀取結果不會觸發新的搜尋。

```csharp
case "getfounditems":
                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetFoundItems

`GetFoundItems` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[] GetFoundItems() => _foundItems.ToArray();
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetFoundItems`.

外部指令的結果：Array<Integer> - 依上次搜尋順序的單獨陣列 serial/ID。如果沒有匹配項，則清空 Array。不含 graphic、hue 或 Amount。變更傳回的陣列不會編輯已儲存的搜尋清單。


## 範例

### 取得清單大小

```vb
# 取得清單大小
#
# 建立上次常規搜尋的清單 ID 的副本。
#
# Array<Integer> 是一個單獨的陣列 serial/ID，按照上次搜尋的順序排列。如果沒有匹配項，則清空 Array。不含 graphic、hue 或
# Amount。變更傳回的陣列不會編輯已儲存的搜尋清單。

SUB Main()
    # 背包裡的金幣通常的FindType是預先製作好的。沒有參數。
    # 长度-记录数/ID。这不是堆栈中 Amount 的总和。空列表给出 0。

    # 背包裡的金幣通常的FindType是預先製作好的。沒有參數。
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**參數與執行說明:**

- 背包裡的金幣通常的FindType是預先製作好的。沒有參數。
- 长度-记录数/ID。这不是堆栈中 Amount 的总和。空列表给出 0。

### 繞過所有找到的ID

```vb
# 繞過所有找到的ID
#
# 建立上次常規搜尋的清單 ID 的副本。
#
# Array<Integer> 是一個單獨的陣列 serial/ID，按照上次搜尋的順序排列。如果沒有匹配項，則清空 Array。不含 graphic、hue 或
# Amount。變更傳回的陣列不會編輯已儲存的搜尋清單。

SUB Main()
    # 背包裡的金幣通常的FindType是預先製作好的。沒有參數。
    # items[i] - 數位 serial。 Hex 僅用於輸出。循环不访问最后一个索引。

    # 背包裡的金幣通常的FindType是預先製作好的。沒有參數。
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- 背包裡的金幣通常的FindType是預先製作好的。沒有參數。
- items[i] - 數位 serial。 Hex 僅用於輸出。循环不访问最后一个索引。

### 阅读前检查第一个条目

```vb
# 阅读前检查第一个条目
#
# 建立上次常規搜尋的清單 ID 的副本。
#
# Array<Integer> 是一個單獨的陣列 serial/ID，按照上次搜尋的順序排列。如果沒有匹配項，則清空 Array。不含 graphic、hue 或
# Amount。變更傳回的陣列不會編輯已儲存的搜尋清單。

SUB Main()
    # 背包裡的金幣通常的FindType是預先製作好的。沒有參數。
    # 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

    # 背包裡的金幣通常的FindType是預先製作好的。沒有參數。
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**參數與執行說明:**

- 背包裡的金幣通常的FindType是預先製作好的。沒有參數。
- 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

---

[ru](API-UO-GetFoundItems) · [en](API-UO-GetFoundItems-en) · [uk](API-UO-GetFoundItems-uk) · [de](API-UO-GetFoundItems-de) · [fr](API-UO-GetFoundItems-fr) · [it](API-UO-GetFoundItems-it) · [es](API-UO-GetFoundItems-es) · [zh-tw](API-UO-GetFoundItems-zh-tw) · [ja](API-UO-GetFoundItems-ja) · [ko](API-UO-GetFoundItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
