# UO.GetMultis

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

客戶端識別為 house/multi 的載入物件清單。

## 完整語法

```text
UO.GetMultis() -> Any
```

## 參數

沒有參數。

## 傳回值

Array<Integer> - serial 世界物品，IsHouse 返回 1。如果沒有此類對象，則清空 Array。這是 ID 房屋，不是圖形組件列表，不是座標，也不是伺服器上所有房屋的列表。

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- Array 是一個數組，索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。
- 數據是從載入的世界項目中讀取的。對於一棟房屋的組件，使用 GetMultiAllParts(serial)。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

客戶端識別為 home/multi 的已載入物件清單。此階段呼叫`GetWorldItems`、`IsHouse`。讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。 Array 是一個數組，其索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。數據是從載入的世界項目中讀取的。對於一棟房屋的組件，使用 GetMultiAllParts(serial)。

```csharp
case "getmultis":
                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetWorldItems

`GetWorldItems` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetWorldItems`.

#### 3. IsHouse

`IsHouse` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`Get`。

```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsHouse`.

外部指令的結果：Array<Integer> - serial 世界對象，其中 IsHouse 傳回 1。如果沒有此類對象，則清空 Array。這是 ID 房屋，不是圖形組件列表，不是座標，也不是伺服器上所有房屋的列表。


## 範例

### 取得清單大小

```vb
# 取得清單大小
#
# 客戶端識別為 house/multi 的載入物件清單。
#
# Array<Integer> - serial 世界物品，IsHouse 返回 1。如果沒有此類對象，則清空 Array。這是 ID
# 房屋，不是圖形組件列表，不是座標，也不是伺服器上所有房屋的列表。

SUB Main()
    # 沒有參數；選擇加載的房屋/multi 項目。
    # 长度-记录数/ID。这不是堆栈中 Amount 的总和。空列表给出 0。

    # 沒有參數；選擇加載的房屋/multi 項目。
    VAR items = UO.GetMultis()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**參數與執行說明:**

- 沒有參數；選擇加載的房屋/multi 項目。
- 长度-记录数/ID。这不是堆栈中 Amount 的总和。空列表给出 0。

### 繞過所有找到的ID

```vb
# 繞過所有找到的ID
#
# 客戶端識別為 house/multi 的載入物件清單。
#
# Array<Integer> - serial 世界物品，IsHouse 返回 1。如果沒有此類對象，則清空 Array。這是 ID
# 房屋，不是圖形組件列表，不是座標，也不是伺服器上所有房屋的列表。

SUB Main()
    # 沒有參數；選擇加載的房屋/multi 項目。
    # items[i] - 數位 serial。 Hex 僅用於輸出。循环不访问最后一个索引。

    # 沒有參數；選擇加載的房屋/multi 項目。
    VAR items = UO.GetMultis()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- 沒有參數；選擇加載的房屋/multi 項目。
- items[i] - 數位 serial。 Hex 僅用於輸出。循环不访问最后一个索引。

### 阅读前检查第一个条目

```vb
# 阅读前检查第一个条目
#
# 客戶端識別為 house/multi 的載入物件清單。
#
# Array<Integer> - serial 世界物品，IsHouse 返回 1。如果沒有此類對象，則清空 Array。這是 ID
# 房屋，不是圖形組件列表，不是座標，也不是伺服器上所有房屋的列表。

SUB Main()
    # 沒有參數；選擇加載的房屋/multi 項目。
    # 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

    # 沒有參數；選擇加載的房屋/multi 項目。
    VAR items = UO.GetMultis()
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

- 沒有參數；選擇加載的房屋/multi 項目。
- 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

---

[ru](API-UO-GetMultis) · [en](API-UO-GetMultis-en) · [uk](API-UO-GetMultis-uk) · [de](API-UO-GetMultis-de) · [fr](API-UO-GetMultis-fr) · [it](API-UO-GetMultis-it) · [es](API-UO-GetMultis-es) · [zh-tw](API-UO-GetMultis-zh-tw) · [ja](API-UO-GetMultis-ja) · [ko](API-UO-GetMultis-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
