# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除整個命名過濾器或其中選定的規則。當需要允許特定 type 或 hue 返回搜索，同時保留其他排除項時使用。

## 完整語法

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## 參數

- `list` — 任意非空名稱，例如 "loot_skip"。該名稱不區分大小寫。這不是物品的名稱，不是容器的serial，也不是FindList的名稱。
- `type` — Graphic/type 專案或 body mobile。例如，0x0EED是金色，0x0191是女性人體。數字或數字字串（"0x0EED"、"3821"）；-1/其他負/0xFFFF - 任何type。不允許大於65535的值。對於多個type，新增多個規則。如果沒有轉移，則刪除整個清單；如果在沒有 color 的情況下傳輸 - 該特定 type 的所有規則。
- `color` — Hue：0 - 僅未上漆，0x0044 - 確切顏色的範例；負數或 0xFFFF - 任意。不允許大於65535的值。在 Add 中，預設值為 -1。一條規則內的Type和hue透過AND條件連接；不同的規則 - 或。刪除時，設定精確的規則遮罩；-1 刪除了「任何顏色」規則，而不是所有單獨的顏色。

## 傳回值

Unit - 無值。用作單獨的行，無需 VAR result = 且無需檢查 =True。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

## 行為

- 數字3821和字串"0x0EED"表示1個type。刪除不存在的規則不會改變任何內容。即使清單本身被刪除，所選清單的名稱也會保留；它變得空了。
- 命名清單包含規則graphic/type + hue，常規清單Ignore包含特定的serial。這些是不同的過濾器：當搜尋支援它們時，它們就會被組合起來。物件對直接 UseObject/MoveItem 保持可見和可訪問；這不是Hide，也不是行動禁令。
- 列表名稱不區分大小寫；邊緣空間被移除。一個命名清單處於活動狀態，最初為 default。 AddIgnoreList 不會自動選擇它。 SelectIgnoreList("") 僅停用指定的過濾器。
- 這些規則適用於新搜索，包括新增後上傳的項目。在新的搜尋之前，不會重新計算已接收到的陣列和先前的結果 FindCount。除非您想排除所有內容，否則請勿選擇具有規則 -1,-1 的清單。
- 考慮過濾器 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 和擴展樣本 GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True，如果提供的話，會繞過和 serial， 和 type/hue。完整列表 GetContent/GetEquipment, GetWorldItems() 沒有爭論和言語 FindMobile(human,near,...) 不要使用這些規則。
- GetIgnoreList 僅傳回明確新增的 serial；指定清單的行不包含在此陣列中。 IgnoreReset 清除整個 serial 過濾器，IgnoreOff(serial) 清除一個 serial 異常；命名的規則將被保留。不含參數的 ClearIgnoreList() 會清除兩個視圖。
- 該狀態屬於客戶端設定檔腳本的一般狀態；該變更會影響具有此狀態的其他腳本。這些設定包含在已儲存的快照中。更改規則後，另一個腳本已經可以使用先前拍攝的快照執行搜尋 - 下一次搜尋將看到更新。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteLegacyManualAlias

解析清單名稱和數字參數；呼叫 Add/Remove/Clear 或更改 SelectedIgnoreList。

Unit：無值。不查詢伺服器也不移動項目。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

搜尋一次取得所選清單的不可變快照。

載入新項目時，serial 集不會成長。空名稱會停用指定的篩選器。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

檢查精確的 type/hue 和任何 type/hue 的遮罩。

檢查數字對而不解析每個物件上的字串。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

將所選清單的規則與 serial 篩選器和其他搜尋條件結合。

排除的物件不包含在新結果/計數器中。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

將同名過濾器的快照套用到所選 FindList 的行。

includeIgnored 模式繞過命名規則和 serial 例外。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

這些範例將清單配置與清單包含和搜尋分開。清單的名稱是任意的； 0x0EED 是黃金的 graphic，而不是單獨堆疊的 ID。


## 範例

### 刪除整個集合

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # 現在的結果取決於世界和通常的 serial 例外。
END SUB
```

**參數與執行說明:**

- 僅刪除 temporary。其他列表和Ignore(serial)保留。

### 允許一個 type 的所有顏色

```vb
SUB Main()
    # 兩條長袍規則都已被刪除，但黃金規則仍然存在。其他類型的通用規則 -1、type-any 如果添加，則不會自行刪除。
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**參數與執行說明:**

- 兩條長袍規則都已被刪除，但黃金規則仍然存在。其他類型的通用規則 -1、type-any 如果添加，則不會自行刪除。

### 僅刪除確切的顏色規則

```vb
SUB Main()
    # 68 = 0x0044：數字形式相同。未染色的長袍仍然被排除在外。如果這個type還有hue=-1的規則，則會繼續排除顏色68。
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**參數與執行說明:**

- 68 = 0x0044：數字形式相同。未染色的長袍仍然被排除在外。如果這個type還有hue=-1的規則，則會繼續排除顏色68。

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
