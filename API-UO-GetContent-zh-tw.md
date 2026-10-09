# UO.GetContent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

直接讀取地面上貨櫃或裝載物品的內容。

## 完整語法

```text
UO.GetContent(ID:Any) -> Any
```

## 參數

- `ID` — Serial/ID 具體對象： Integer, 小數/hex-字串或設定別名 self, backpack, lasttarget, lastobject 或姓名 AddObject。這不是 graphic/type。弦樂 my/backpack 選擇背包。僅明確 0, "0" 或者 "ground" 選擇土地。別名未知、背包遺失、陰性 ID 或不適當的值類型會導致空數組。

## 傳回值

Array<Integer> - 每個直接子項的 serial。對於 ground/0 - 容器外的物品；考慮兩個常見的接地標記 0 和 0xFFFFFFFF。如果沒有條目，則傳回空的 Array。此清單包含 ID，而不是 type，且沒有層。

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- Array 是一個數組，索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。
- 沒有嵌套袋的遞歸遍歷、按距離排序、或 Ignore 或 FindDistance/FindVertical 過濾器。常规FindType的快照没有变化。
- 未打開的箱子可能看起來是空的：沒有收到資料並不能證明伺服器是空的。首先使用打開的容器並等待其內容物。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

直接讀取地面上貨櫃或裝載物品的內容。此階段呼叫`GetEquipment`、`GetContent`。讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。 Array 是一個數組，其索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。沒有嵌套袋的遞歸遍歷、按距離排序、或 Ignore 或 FindDistance/FindVertical 過濾器。普通FindType的照片沒有變化。未打開的箱子可能看起來是空的：沒有收到資料並不能證明伺服器是空的。首先使用打開的容器並等待其內容物。

```csharp
case "getcontent":
                case "getequipment":
                {
                    InjectionValue selection = arguments[0];
                    bool ground = false, explicitZero;
                    int container;
                    if (selection.Kind == InjectionValueKind.String)
                    {
                        string text = Text(0).Trim();
                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);
                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;
                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)
                            ? bridge.Backpack : GetObject(text);
                    }
                    else
                    {
                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)
                            return new InjectionValue(Array.Empty<InjectionValue>());
                        container = Arg(0);
                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;
                    }
                    // Only an explicit ground/zero selector may query world items.
                    if (container < 0 || container == 0 && !ground && !explicitZero)
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);
                    int[] items = equipment
                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)
                        : bridge.GetContent(container);
                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());
                }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetObject

`GetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetObject`.

#### 3. GetObject

`GetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetObject`.

#### 4. GetObject

`GetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetObject`.

#### 5. GetObject

`GetObject` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; 功能 `GetObject`.

#### 6. GetEquipment

`GetEquipment` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)
            .Select(item => (int)item.Serial).ToArray());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetEquipment`.

#### 7. GetContent

`GetContent` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))
            .Select(item => (int)item.Serial).ToArray());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetContent`.

外部指令的結果是： Array<Integer> - 每個直接子級的 serial。對於 ground/0 - 容器外的物品；考慮兩個常見的接地標記 0 和 0xFFFFFFFF。如果沒有條目，則傳回空的 Array。此清單包含 ID，而不是 type，且沒有層。


## 範例

### 取得清單大小

```vb
# 取得清單大小
#
# 直接讀取地面上貨櫃或裝載物品的內容。
#
# Array<Integer> - 每個直接子項的 serial。對於 ground/0 - 容器外的物品；考慮兩個常見的接地標記 0 和 0xFFFFFFFF。如果沒有條目，則傳回空的
# Array。此清單包含 ID，而不是 type，且沒有層。

SUB Main()
    # ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
    # 长度-记录数/ID。这不是堆栈中 Amount 的总和。空列表给出 0。

    # ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
    VAR items = UO.GetContent('backpack')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**參數與執行說明:**

- ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
- 长度-记录数/ID。这不是堆栈中 Amount 的总和。空列表给出 0。

### 繞過所有找到的ID

```vb
# 繞過所有找到的ID
#
# 直接讀取地面上貨櫃或裝載物品的內容。
#
# Array<Integer> - 每個直接子項的 serial。對於 ground/0 - 容器外的物品；考慮兩個常見的接地標記 0 和 0xFFFFFFFF。如果沒有條目，則傳回空的
# Array。此清單包含 ID，而不是 type，且沒有層。

SUB Main()
    # ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
    # items[i] - 數位 serial。 Hex 僅用於輸出。循环不访问最后一个索引。

    # ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
    VAR items = UO.GetContent('backpack')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
- items[i] - 數位 serial。 Hex 僅用於輸出。循环不访问最后一个索引。

### 阅读前检查第一个条目

```vb
# 阅读前检查第一个条目
#
# 直接讀取地面上貨櫃或裝載物品的內容。
#
# Array<Integer> - 每個直接子項的 serial。對於 ground/0 - 容器外的物品；考慮兩個常見的接地標記 0 和 0xFFFFFFFF。如果沒有條目，則傳回空的
# Array。此清單包含 ID，而不是 type，且沒有層。

SUB Main()
    # ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
    # 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

    # ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
    VAR items = UO.GetContent('backpack')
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

- ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
- 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

### 取得所有下載的土地項目

```vb
# 取得所有下載的土地項目
#
# 直接讀取地面上貨櫃或裝載物品的內容。
#
# Array<Integer> - 每個直接子項的 serial。對於 ground/0 - 容器外的物品；考慮兩個常見的接地標記 0 和 0xFFFFFFFF。如果沒有條目，則傳回空的
# Array。此清單包含 ID，而不是 type，且沒有層。

SUB Main()
    # ID="ground" 明確選擇陸地。 NPC/玩家不在這個清單中。
    # 這裡的搜尋半徑不限於FindDistance。對於濾波器 type 和距離，有 GetWorldItems(type,color,distance)。

    # ID="ground" 明確選擇陸地。 NPC/玩家不在這個清單中。
    VAR groundItems = UO.GetContent('ground')
    UO.Print(STR(GetArrayLength(groundItems)))
END SUB
```

**參數與執行說明:**

- ID="ground" 明確選擇陸地。 NPC/玩家不在這個清單中。
- 這裡的搜尋半徑不限於FindDistance。對於濾波器 type 和距離，有 GetWorldItems(type,color,distance)。

---

[ru](API-UO-GetContent) · [en](API-UO-GetContent-en) · [uk](API-UO-GetContent-uk) · [de](API-UO-GetContent-de) · [fr](API-UO-GetContent-fr) · [it](API-UO-GetContent-it) · [es](API-UO-GetContent-es) · [zh-tw](API-UO-GetContent-zh-tw) · [ja](API-UO-GetContent-ja) · [ko](API-UO-GetContent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
