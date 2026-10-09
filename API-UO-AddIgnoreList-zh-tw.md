# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

準備一組在搜尋時應跳過的命名事物：例如，不要選擇金色或不要選擇某種顏色的事物。該規則是由 type 和 hue 設定的，因此它適用於所有合適的對象，包括後來出現的對象。設定完成後，啟用透過SelectIgnoreList撥號。

## 完整語法

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## 參數

- `list` — 任意非空名稱，例如 "loot_skip"。該名稱不區分大小寫。這不是物品的名稱，不是容器的serial，也不是FindList的名稱。
- `type` — Graphic/type 專案或 body mobile。例如，0x0EED是金色，0x0191是女性人體。數字或數字字串（"0x0EED"、"3821"）；-1/其他負/0xFFFF - 任何type。不允許大於65535的值。對於多個type，新增多個規則。
- `color` — Hue：0 - 僅未上漆，0x0044 - 確切顏色的範例；負數或 0xFFFF - 任意。不允許大於65535的值。在 Add 中，預設值為 -1。一條規則內的Type和hue透過AND條件連接；不同的規則 - 或。

## 傳回值

Unit - 無值。用作單獨的行，無需 VAR result = 且無需檢查 =True。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

## 行為

- 新增至由 FIRST 參數指定的列表，無論目前選擇的列表為何。重複的數字相同的對不會重複。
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

### 在地面上搜索時跳過所有金堆

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # 我們正在尋找任何剩餘的 type，而不是特定的黃金。
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**參數與執行說明:**

- loot_skip 是集合的名稱。省略的color表示任意hue。 FindType 傳回 hex - 字串 ID 或空字串；這裡結果儲存在 next_loot 下並且該項目未移動。搜尋土地也可以找到mobile。

### 僅排除長袍的一種顏色

```vb
SUB Main()
    # 0x1F03 - graphic 長袍； 0x0044 是受保護顏色的範例。 Robu另一個hue搜尋允許。這是透過過濾搜尋來防止選擇，而不是透過眾所周知的 ID 來防止直接 MoveItem。
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**參數與執行說明:**

- 0x1F03 - graphic 長袍； 0x0044 是受保護顏色的範例。 Robu另一個hue搜尋允許。這是透過過濾搜尋來防止選擇，而不是透過眾所周知的 ID 來防止直接 MoveItem。

### 建立兩個獨立的集合並包含一個

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # 目前，僅黃金被排除在外。這不是兩個清單的並集。
    UO.SelectIgnoreList("skip_robes")
    # 長袍現在被排除在外；黃金過濾器不再起作用。
END SUB
```

**參數與執行說明:**

- 規則儲存在兩個清單中。要同時排除金幣和長袍，請將 type 加入到一個清單中。

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
