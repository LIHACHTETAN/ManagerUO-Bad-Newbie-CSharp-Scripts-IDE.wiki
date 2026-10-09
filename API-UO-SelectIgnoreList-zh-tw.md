# UO.SelectIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

切換活動的命名搜尋過濾器。在不刪除已儲存的規則的情況下更改挖掘、排序和定位之間的例外集非常有用。該命令本身不執行搜尋。

## 完整語法

```text
UO.SelectIgnoreList(list:Any) -> Unit
```

## 參數

- `list` — 任意非空名稱，例如 "loot_skip"。該名稱不區分大小寫。這不是物品的名稱，不是容器的serial，也不是FindList的名稱。這裡也可以接受空字串 ""：停用命名規則。

## 傳回值

Unit - 無值。用作單獨的行，無需 VAR result = 且無需檢查 =True。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

## 行為

- 不存在的名稱會選擇空過濾器。已故的AddIgnoreList這個名字將在接下來的搜尋中開始行動。無論選擇如何，常規 Ignore(serial) 都會繼續運作。
- 命名清單包含規則graphic/type + hue，常規清單Ignore包含特定的serial。這些是不同的過濾器：當搜尋支援它們時，它們就會被組合起來。物件對直接 UseObject/MoveItem 保持可見和可訪問；這不是Hide，也不是行動禁令。
- 列表名稱不區分大小寫；邊緣空間被移除。一個命名清單處於活動狀態，最初為 default。 AddIgnoreList 不會自動選擇它。 SelectIgnoreList("") 僅停用指定的過濾器。
- 這些規則適用於新搜索，包括新增後上傳的項目。在新的搜尋之前，不會重新計算已接收到的陣列和先前的結果 FindCount。除非您想排除所有內容，否則請勿選擇具有規則 -1,-1 的清單。
- 考慮過濾器 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 和擴展樣本 GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True，如果提供的話，會繞過和 serial， 和 type/hue。完整列表 GetContent/GetEquipment, GetWorldItems() 沒有爭論和言語 FindMobile(human,near,...) 不要使用這些規則。
- GetIgnoreList 僅傳回明確新增的 serial；指定清單的行不包含在此陣列中。 IgnoreReset 清除整個 serial 過濾器，IgnoreOff(serial) 清除一個 serial 異常；命名的規則將被保留。不含參數的 ClearIgnoreList() 會清除兩個視圖。
- 該狀態屬於客戶端設定檔腳本的一般狀態；該變更會影響具有此狀態的其他腳本。這些設定包含在已儲存的快照中。更改規則後，另一個腳本已經可以使用先前拍攝的快照執行搜尋 - 下一次搜尋將看到更新。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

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

### 切換排序模式

```vb
# 切換排序模式
#
# 切換活動的命名搜尋過濾器。更改產品之間的例外集很有用，
# 排序和選擇目標而不刪除已儲存的規則。搜尋本身並不
# 執行。
#
# Unit - 無值。用作單獨的行，無需 VAR result = 且無需檢查 =True。
# 該命令改變本地過濾器；不返回物品數量並且不發送任何東西
# 伺服器。

SUB Main()
    # SORT 和 sort 是一個清單。搜尋選擇第一個允許的背包物件；儲存名稱
    # 受不了了。

    UO.AddIgnoreList("sort", 0x0EED)
    UO.SelectIgnoreList("SORT")
    VAR item = UO.FindType(-1, -1, "backpack")
    IF item <> "" THEN
        UO.AddObject("sort_candidate", item)
    END IF
END SUB
```

**參數與執行說明:**

- SORT 和 sort 是一個清單。搜尋選擇第一個允許的背包物件；保存名稱並不會轉移它。

### 停用規則 type，自行儲存集

```vb
SUB Main()
    UO.SelectIgnoreList("")
    # 黃金同樣是可以接受的，只要它的 serial 不被單獨忽略。
    VAR gold = UO.FindType(0x0EED, -1, "backpack")
    IF gold <> "" THEN
        UO.AddObject("gold_candidate", gold)
    END IF
END SUB
```

**參數與執行說明:**

- 空白行僅停用指定的過濾器。要稍後恢復它，請再次傳遞設定名稱。

### 選擇名稱後準備過濾器

```vb
# 選擇名稱後準備過濾器
#
# 切換活動的命名搜尋過濾器。更改產品之間的例外集很有用，
# 排序和選擇目標而不刪除已儲存的規則。搜尋本身並不
# 執行。
#
# Unit - 無值。用作單獨的行，無需 VAR result = 且無需檢查 =True。
# 該命令改變本地過濾器；不返回物品數量並且不發送任何東西
# 伺服器。

SUB Main()
    # 在新增規則之前，later 為空。添加後，沒有一疊金幣超過下一疊
    # 搜索，即使它剛剛出現。

    UO.SelectIgnoreList("later")
    UO.AddIgnoreList("later", 0x0EED)
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item = "" THEN
        UO.Print("Gold is excluded by the selected rule")
    END IF
END SUB
```

**參數與執行說明:**

- 在新增規則之前，later 為空。添加後，即使金幣剛剛出現，也不會再通過下一次搜索。

---

[ru](API-UO-SelectIgnoreList) · [en](API-UO-SelectIgnoreList-en) · [uk](API-UO-SelectIgnoreList-uk) · [de](API-UO-SelectIgnoreList-de) · [fr](API-UO-SelectIgnoreList-fr) · [it](API-UO-SelectIgnoreList-it) · [es](API-UO-SelectIgnoreList-es) · [zh-tw](API-UO-SelectIgnoreList-zh-tw) · [ja](API-UO-SelectIgnoreList-ja) · [ko](API-UO-SelectIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
