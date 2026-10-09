# UO.FindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在多個 type/hue 中搜尋下載的項目或 mobiles。以字串形式傳回第一個 serial，並儲存 FindItem、FindCount 和 GetFoundItems 的整個排序結果。

## 完整語法

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

## 參數

- `list` — 非空集合名稱AddFindList；或數字 type 的平面數組；或由 |、逗號、分號或空格分隔的類型字串，例如 "0x0EED|0x0F7A"。陣列/字串類型使用任何 hue。不支援數組內的 [type,hue] 對；對於 hue，建立一個命名集。條目的順序決定了優先順序。該物品的 Graphic/type 是 body mobile，而不是 serial。通常為Integer、0..65535，包括0x0EED；-1或0xFFFF在搜尋時表示任意type。為每個條目提供一個值。透過單獨的呼叫添加多種類型。
- `container` — 預設-1：根容器為角色的物品（包括嵌套的袋子和裝備）。 "my" = -1。 ground、"ground"、UO.Ground()、數位0或1選擇世界：地面上的物品和mobiles，self除外。容器 "backpack" 或 serial >1 僅搜尋直接內容，不進行遞迴。物件別名解析為 serial；錯誤的別名可能會給出 0，因此請提前使用 GetSerial 進行檢查。
- `distance` — 根據max(abs(dx),abs(dy))的非負小區半徑；對角線 - 一個單元格。影響ground的搜尋；容器的直接內容物不受距離限制。預設情況下，如果參數為負，則採用 UO.FindDistance()。 0 - 與 X/Y 相同。
- `notoriety` — 預設 -1，任何代碼。一個數字，一個字串 "5|6" 或指定允許代碼的平面數字數組 mobiles;有了這樣的過濾器 Items 排除。代碼： 0 未知 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable;該關係的含義由伺服器決定。空面膜/any/-1 沒有特定代碼則不限制。混合時 wildcard 並且特定代碼仍然是一個限制。有效標記旁邊的非數字標記將被忽略；僅由錯誤標記組成的遮罩找不到任何內容。
- `nearest` — 預設為 FALSE。 FALSE/0：先寫入優先權list，然後寫入較低優先權serial。 TRUE/1：距離優先，然後錄製優先，然後是 serial。這是一個命令，而不是額外的過濾器。
- `maxZ` — Z 和字元之間可接受的絕對差異（包含在內）。預設或如果參數為負數，則使用 UO.FindVertical() ； 0 只允許相同的 Z。對於明確的 serial 容器 >1，取載入容器的 Z（如果沒有，則取 Z 的東西）；對於其他模式 - Z 候選。 gump中事物的座標不是世界的高度。
- `includeIgnored` — 預設情況下，排除給定 runtime 的 FALSE: serial 和 Ignore。 TRUE/1 僅將其包含在此搜尋中，不會清除 Ignore。

## 傳回值

String：第一個結果的 hex-serial（例如 "0x40000011"）或空字串 ""（如果沒有符合項目）。這是 ID，而不是 type，數量而不是 Boolean：檢查 result <> ""，而不是 result = TRUE。對於正常的非空請求，FindItem 將相同的 ID 儲存為數字，FindCount() - distinct 物件的數量，GetFoundItems() - 其數字 serial 的陣列。

## 行為

- 1 到 7 位置參數；你只能跳過尾巴。若要指定 maxZ，請明確傳遞前面的參數。搜尋是基於本機載入狀態同步的：不開啟容器、不載入內容、不檢查視線/可用性、不攻擊。
- 每個物件都被包含一次，即使它符合多個規則。它的優先順序是第一個匹配的條目。未知名稱嘗試被解析為類型字串；不可讀的 type/hue 會導致轉換錯誤。
- 非空查詢會在選擇前清除先前的 FindItem/FindCount/GetFoundItems；沒有匹配項留下空結果。例外：空數組或空字串 list 在呼叫搜尋之前傳回 "" 並保留先前的結果。在這樣的呼叫之後，不要將 FindCount 視為新結果。
- 更改 AddFindList/ClearFindList/DeleteFindList 的定義不會更改已找到的集。此 runtime 中的另一個搜尋取代了 FindItem 和整個數組，因此在巢狀搜尋之前儲存 GetFoundItems。
- 定義位於給定腳本狀態 runtime 中。獨立其他runtime有自己的一套；關閉 IDE 視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的設備，請先呼叫 ClearFindList("name")。變更定義不會清除已收到的 FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字 0x0EED 儲存為 "3821"，字串 "0x0EED" 儲存為 "0x0EED"。搜尋將兩個選項轉換為數字，DeleteFindList 精確比較已儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. CompactFindList

解析命名清單或解析類型，取代 defaults；轉換容器和遮罩 notoriety。

將單一數組 type/hue 和所有限制傳輸到 bridge.FindList；serial 變成 hex 字串。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindList`.

#### 2. ParseIntMask

收集允許的代碼； invalid-only 面罩帶有特殊的負標記。

此標記應指示沒有匹配項，而不是無限制的搜尋。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 3. FindList

重置先前的結果，檢查 type/hue、容器、Ignore、距離、Z 和 notoriety。

僅選擇已載入的物件； invalid-only 遮罩立即留下空結果。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

#### 4. MatchesFindContainer

區分您自己的物品欄的根、地面和指定容器的直接內容。

半徑應用於 ground 模式。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MatchesFindContainer`.

#### 5. RegisterFound

排序後，將符合的serial和單元數寫入整體結果。

第一個serial指定回傳值；不會新增重複的物件。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RegisterFound`.

下面的 BASIC 幫助程式顯示了結果的設定和使用；世界內部集合的遍歷仍然在客戶端內進行。


## 範例

### 按優先權選擇資源並移動一個堆疊

```vb
SUB BuildLoot()
    # 僅清除我們的集合可以防止再次呼叫時出現重複。
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    VAR item = UO.FindList("loot", ground, 2, -1, FALSE, 5)
    IF item = "" THEN
        RETURN
    END IF
    # count=0：整個選定的堆疊。伺服器檢查傳輸的可能性。
    VAR accepted = UO.MoveItem(item, 0, "backpack")
    IF accepted = 0 THEN
        UO.Print("Move was not accepted")
    END IF
END SUB
```

**參數與執行說明:**

- 在 FALSE 處，即使距離更遠，黃金也優先於第二個 type。半徑2和maxZ=5限制候選；他們不保證拿起該東西的權利。
- 這是一個真實的遊戲動作：僅傳輸找到的第一個物件。結果 MoveItem 並不表示伺服器已確認整個移動。

### 儲存兩個notoriety中最接近的mobile

```vb
SUB Main()
    # 沒有命名清單的類型字串，任意 hue。
    VAR target = UO.FindList("0x0190|0x0191", ground, 12, "5|6", TRUE, 10, FALSE)
    IF target <> "" THEN
        UO.AddObject("candidate", target)
        UO.Print("Candidate: " + UO.GetName(target))
    END IF
END SUB
```

**參數與執行說明:**

- 七個參數：兩個body，世界，半徑12，代碼5或6，最接近的在前，差值Z不超過10，忽略排除。只有選擇和保存；攻擊腳本必須單獨檢查合適的條件。

### 從數組計算多種類型的股票

```vb
SUB Main()
    DIM types[1]
    types[0] = 0x0EED
    types[1] = 0x0F7A
    VAR first = UO.FindList(types, "backpack")
    VAR total = 0
    IF first <> "" THEN
        VAR items = UO.GetFoundItems()
        FOR EACH item IN items
            # ID -> 該特定堆疊的數量。
            total += UO.FindCount(item)
        NEXT
    END IF
    IF total < 100 THEN
        UO.Print("Stock below limit: " + CStr(total))
    END IF
END SUB
```

**參數與執行說明:**

- DIM types[1] 在此引擎中建立索引 0 和 1。兩種類型的單位相加，而不是棧的數量。 backpack僅限於直接內容；這裡不包括插入式袋子。

---

[ru](API-UO-FindList) · [en](API-UO-FindList-en) · [uk](API-UO-FindList-uk) · [de](API-UO-FindList-de) · [fr](API-UO-FindList-fr) · [it](API-UO-FindList-it) · [es](API-UO-FindList-es) · [zh-tw](API-UO-FindList-zh-tw) · [ja](API-UO-FindList-ja) · [ko](API-UO-FindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
