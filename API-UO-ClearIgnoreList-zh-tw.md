# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

重置搜尋例外。同名-只有一套type/hue。無參數 - 所有命名集和所有透過 Ignore 新增的 serial。使用乾淨的規則開始新的排序很有用。

## 完整語法

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## 參數

- `list` — 任意非空名稱，例如 "loot_skip"。該名稱不區分大小寫。這不是物品的名稱，不是容器的serial，也不是FindList的名稱。選修的。它的缺失意味著全面重置，而不僅僅是活動清單。

## 傳回值

Unit - 無值。用作單獨的行，無需 VAR result = 且無需檢查 =True。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

## 行為

- ClearIgnoreList("name") 的結果與 DeleteIgnoreList("name") 等效。這裡不允許有空字串；要停用而不刪除，請使用 SelectIgnoreList("")。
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

### 清除臨時集，保留其餘集

```vb
SUB Main()
    # 刪除了 temporary，keep 繼續排除長袍。常規清單 serial 不會被清除。
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**參數與執行說明:**

- 刪除了 temporary，keep 繼續排除長袍。常規清單 serial 不會被清除。

### 開始搜索，沒有先前的異常

```vb
SUB Main()
    # 如果沒有參數，兩種類型的異常都會拋出。舊變數/陣列不會被清除。新的 FindType 重新產生結果。
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**參數與執行說明:**

- 如果沒有參數，兩種類型的異常都會拋出。舊變數/陣列不會被清除。新的 FindType 重新產生結果。

### 替換集合的內容

```vb
SUB Main()
    # 在新增規則之前，舊的 sorting 規則已被刪除：長袍上全是金色，只有 0x0044 顏色。在單獨的命令之間，另一個腳本可能會看到中間狀態。
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**參數與執行說明:**

- 在新增規則之前，舊的 sorting 規則已被刪除：長袍上全是金色，只有 0x0044 顏色。在單獨的命令之間，另一個腳本可能會看到中間狀態。

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
