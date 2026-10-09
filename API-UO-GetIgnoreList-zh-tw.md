# UO.GetIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

顯示透過 Ignore 新增至 serial 濾鏡的特定 ID。幫助檢查哪些項目已被處理並排除在重新搜尋之外。 AddIgnoreList 中的命名規則 type/hue 不包含在此陣列中。

## 完整語法

```text
UO.GetIgnoreList() -> Any
```

## 參數

沒有參數。

## 傳回值

Array<Integer> — Ignore 清單中的 serial，依 ID 的升序數字順序排列。當列表為空時清空Array。 ID可能已經不存在於世界上；這些是搜尋規則，而不是可見項目的清單。

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- Array 是一個數組，索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。
- 在用戶端中，該集屬於設定檔腳本的一般狀態。此陣列是以下內容的副本：IgnoreOff(serial) 清除一個異常，IgnoreReset 清除所有 serial。它們不會停用選定的 type/hue 規則；它們需要 SelectIgnoreList、DeleteIgnoreList 或 ClearIgnoreList。不含參數的 GetContent/GetEquipment 和 GetWorldItems 本身不套用此濾鏡。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

顯示透過 Ignore 新增至 serial 濾鏡的特定 ID。幫助檢查哪些項目已被處理並排除在重新搜尋之外。 AddIgnoreList 中的命名規則 type/hue 不包含在此陣列中。此階段稱為`GetIgnoreList`。讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。 Array 是一個包含 0 索引的陣列。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。在用戶端中，該集屬於設定檔腳本的一般狀態。此陣列為副本：IgnoreOff(serial) 清除一個異常，IgnoreReset 清除所有 serial。它們不會停用選定的 type/hue 規則；它們需要 SelectIgnoreList、DeleteIgnoreList 或 ClearIgnoreList。不含參數的 GetContent/GetEquipment 和 GetWorldItems 本身不套用此濾鏡。

```csharp
case "getignorelist":
                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetIgnoreList

`GetIgnoreList` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `IgnoredSerials` 的狀態被讀取或改變。

```csharp
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetIgnoreList`.

外部指令的結果：Array<Integer> - Ignore 清單中的 serial，依 ID 的升序數字順序。當列表為空時清空Array。 ID可能已經不存在於世界上；這些是搜尋規則，而不是可見項目的清單。


## 範例

### 取得清單大小

```vb
# 取得清單大小
#
# 顯示透過 Ignore 新增至 serial 濾鏡的特定 ID。幫助檢查哪些項目已被處理並排除在重新搜尋之外。 AddIgnoreList 中的命名規則 type/hue
# 不包含在此陣列中。
#
# Array<Integer> — Ignore 清單中的 serial，依 ID 的升序數字順序排列。當列表為空時清空Array。
# ID可能已經不存在於世界上；這些是搜尋規則，而不是可見項目的清單。

SUB Main()
    # 沒有參數；讀取明顯的 serial 異常的快照。空數組並不意味著沒有命名規則 type/hue。
    # 长度-记录数/ID。这不是堆栈中 Amount 的总和。空列表给出 0。

    # 沒有參數；讀取明顯的 serial 異常的快照。空數組並不意味著沒有命名規則 type/hue。
    VAR items = UO.GetIgnoreList()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**參數與執行說明:**

- 沒有參數；讀取明顯的 serial 異常的快照。空數組並不意味著沒有命名規則 type/hue。
- 长度-记录数/ID。这不是堆栈中 Amount 的总和。空列表给出 0。

### 繞過所有找到的ID

```vb
# 繞過所有找到的ID
#
# 顯示透過 Ignore 新增至 serial 濾鏡的特定 ID。幫助檢查哪些項目已被處理並排除在重新搜尋之外。 AddIgnoreList 中的命名規則 type/hue
# 不包含在此陣列中。
#
# Array<Integer> — Ignore 清單中的 serial，依 ID 的升序數字順序排列。當列表為空時清空Array。
# ID可能已經不存在於世界上；這些是搜尋規則，而不是可見項目的清單。

SUB Main()
    # 沒有參數；讀取明顯的 serial 異常的快照。空數組並不意味著沒有命名規則 type/hue。
    # items[i] - 數位 serial。 Hex 僅用於輸出。循环不访问最后一个索引。

    # 沒有參數；讀取明顯的 serial 異常的快照。空數組並不意味著沒有命名規則 type/hue。
    VAR items = UO.GetIgnoreList()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- 沒有參數；讀取明顯的 serial 異常的快照。空數組並不意味著沒有命名規則 type/hue。
- items[i] - 數位 serial。 Hex 僅用於輸出。循环不访问最后一个索引。

### 阅读前检查第一个条目

```vb
# 阅读前检查第一个条目
#
# 顯示透過 Ignore 新增至 serial 濾鏡的特定 ID。幫助檢查哪些項目已被處理並排除在重新搜尋之外。 AddIgnoreList 中的命名規則 type/hue
# 不包含在此陣列中。
#
# Array<Integer> — Ignore 清單中的 serial，依 ID 的升序數字順序排列。當列表為空時清空Array。
# ID可能已經不存在於世界上；這些是搜尋規則，而不是可見項目的清單。

SUB Main()
    # 沒有參數；讀取明顯的 serial 異常的快照。空數組並不意味著沒有命名規則 type/hue。
    # 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

    # 沒有參數；讀取明顯的 serial 異常的快照。空數組並不意味著沒有命名規則 type/hue。
    VAR items = UO.GetIgnoreList()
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

- 沒有參數；讀取明顯的 serial 異常的快照。空數組並不意味著沒有命名規則 type/hue。
- 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

---

[ru](API-UO-GetIgnoreList) · [en](API-UO-GetIgnoreList-en) · [uk](API-UO-GetIgnoreList-uk) · [de](API-UO-GetIgnoreList-de) · [fr](API-UO-GetIgnoreList-fr) · [it](API-UO-GetIgnoreList-it) · [es](API-UO-GetIgnoreList-es) · [zh-tw](API-UO-GetIgnoreList-zh-tw) · [ja](API-UO-GetIgnoreList-ja) · [ko](API-UO-GetIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
