# UO.GetWorldItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回世界專案或選定容器的陣列 ID。

## 完整語法

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

## 參數

- `type` — 過濾形式的第一個參數：graphic/type、-1 或 0xFFFF - 任意。這不是serial。如果沒有所有參數，則使用不含過濾的單獨形式。
- `color` — Hue;預設-1，任意顏色。 0xFFFF 也接受任何 hue。
- `distance` — 根據 X/Y 的單元格半徑。負值或缺失使用FindDistance；0表示同一小區。對於容器，檢查到容器的距離，而不是其內部 X/Y。
- `container` — 預設是地球。 ground、數字 0/1 及其字串 - 接地。 backpack、my和數位-1是背包的直接內容。 Serial/hex-容器的字串/別名-其直接內容；self 選擇父級為角色的項目。未知的名字和丟失的背包給了一個空數組，而不是土地。
- `nearest` — 預設為 FALSE。 TRUE 按距離排序，然後按數字 serial 排序。對於一個容器，所有結果的距離是相同的。
- `maxZ` — 相對於 self 的允許高度差。負值或缺失使用FindVertical；0要求高度相同。在容器中，取容器本身的高度。

## 傳回值

Array<Integer> - serial/ID 項目，而不是 type、座標或 Amount。空 Array，沒有匹配項。 GetWorldItems() 返回容器外所有已載入的物品，不含 Ignore/範圍/高度；GetWorldItems(type,...) 使用列出的濾波器和 Ignore。 NPC/玩家不以任何形式包含在內。

## 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- Array 是一個數組，索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。
- FindItem/FindCount/GetFoundItems 影像不會改變。團隊不會打開容器或檢查封閉的袋子。
- 要停用限制，-1 是不夠的：它是目前設定的選擇，而不是無限半徑。指定所需的非負 distance/maxZ 或對所有加載的土地項目使用無參數形式。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

傳回世界專案或選定容器的陣列 ID。

報名表：
```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。

測試片段C#：
```csharp
case "getworlditems":
                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. RegisterCompactSearchApi

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

Array 是一個數組，索引來自 0。儲存在VAR中，訪問前檢查GetArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查 Exists(serial)。

測試片段C#：
```csharp
                string[] names = { "type", "color", "distance", "container", "nearest", "maxZ" };
                targetMetadata.Add(new NativeSubrutineDefinition("UO.GetWorldItems", capturedArity,
                    values => CompactGetWorldItems(values), names.Take(capturedArity).ToArray(), null));
            }

```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `RegisterCompactSearchApi`.

#### 3. GetWorldItems

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

FindItem/FindCount/GetFoundItems 影像不會改變。團隊不會打開容器或檢查封閉的袋子。

測試片段C#：
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetWorldItems`.

#### 4. GetFindVertical

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

要停用限制，-1 是不夠的：它是目前設定的選擇，而不是無限半徑。指定所需的非負 distance/maxZ 或對所有加載的土地項目使用無參數形式。

測試片段C#：
```csharp
public int GetFindVertical() => State.FindVertical;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetFindVertical`.

Array<Integer> - serial/ID 項目，而不是 type、座標或 Amount。空 Array，沒有匹配項。 GetWorldItems() 返回容器外所有已載入的物品，不含 Ignore/範圍/高度；GetWorldItems(type,...) 使用列出的濾波器和 Ignore。 NPC/玩家不以任何形式包含在內。


## 範例

### 計算所有裝載的土地項目

```vb
# 計算所有裝載的土地項目
#
# 傳回世界專案或選定容器的陣列 ID。
#
# Array<Integer> - serial/ID 項目，而不是 type、座標或 Amount。空Array無
# 巧合。 GetWorldItems() 傳回容器外所有已載入的項目，而無需
# Ignore/範圍/高度；GetWorldItems(type,...) 使用所列的濾波器和 Ignore。
# NPC/玩家不以任何形式包含在內。

SUB Main()
    # 無參數：無過濾器的特殊形式。
    # 結果並不意味著所有地圖或伺服器項目。 Ignore 在此不適用。

    VAR items = UO.GetWorldItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**參數與執行說明:**

- 無參數：無過濾器的特殊形式。
- 結果並不意味著所有地圖或伺服器項目。 Ignore 在此不適用。

### 找到最接近的所需類型和顏色的堆疊

```vb
# 找到最接近的所需類型和顏色的堆疊
#
# 傳回世界專案或選定容器的陣列 ID。
#
# Array<Integer> - serial/ID 項目，而不是 type、座標或 Amount。空Array無
# 巧合。 GetWorldItems() 傳回容器外所有已載入的項目，而無需
# Ignore/範圍/高度；GetWorldItems(type,...) 使用所列的濾波器和 Ignore。
# NPC/玩家不以任何形式包含在內。

SUB Main()
    # type=0x0EED - 金子， color=-1 - 任何; distance=5, container=ground, nearest=TRUE, maxZ=3.
    # 第一個條目是最接近匹配的不可忽略的項目；距離不檢查牆壁或
    # 轉移的可用性。

    VAR items = UO.GetWorldItems(0x0EED, -1, 5, 'ground', TRUE, 3)
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print('Nearest ID: 0x' + Hex(item))
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- type=0x0EED - 金子， color=-1 - 任何; distance=5, container=ground, nearest=TRUE, maxZ=3.
- 第一個條目是最接近匹配的不可忽略的項目；距離不會檢查牆壁或攜帶可及性。

### 計算背包的直接內容

```vb
# 計算背包的直接內容
#
# 傳回世界專案或選定容器的陣列 ID。
#
# Array<Integer> - serial/ID 項目，而不是 type、座標或 Amount。空Array無
# 巧合。 GetWorldItems() 傳回容器外所有已載入的項目，而無需
# Ignore/範圍/高度；GetWorldItems(type,...) 使用所列的濾波器和 Ignore。
# NPC/玩家不以任何形式包含在內。

SUB Main()
    # 任意type/color;my 選擇背包。距離20和差值Z 255是指貨櫃。
    # FALSE 保留原始順序。
    # 計算的是直線 items，而不是堆疊中的直線或嵌套袋中的內容。不帶背包
    # 返回空 Array。

    VAR items = UO.GetWorldItems(-1, -1, 20, 'my', FALSE, 255)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**參數與執行說明:**

- 任意type/color;my 選擇背包。距離20和差值Z 255是指貨櫃。 FALSE維持原順序。
- 計算的是直線 items，而不是堆疊中的直線或嵌套袋中的內容。沒有背包，則返回空的Array。

---

[ru](API-UO-GetWorldItems) · [en](API-UO-GetWorldItems-en) · [uk](API-UO-GetWorldItems-uk) · [de](API-UO-GetWorldItems-de) · [fr](API-UO-GetWorldItems-fr) · [it](API-UO-GetWorldItems-it) · [es](API-UO-GetWorldItems-es) · [zh-tw](API-UO-GetWorldItems-zh-tw) · [ja](API-UO-GetWorldItems-ja) · [ko](API-UO-GetWorldItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
