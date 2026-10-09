# UO.AddType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

儲存物件或主體的圖形類型的友善名稱 mobile。例如，在UO.AddType("bandage", 0x0E21)之後，您可以透過名稱"bandage"搜尋或使用繃帶，而無需在每行重複數位type。這是一個名稱 → Graphic 映射設置，而不是建立一個專案或記住一個特定的 ID。

## 完整語法

```text
UO.AddType(name:Any) -> Unit
UO.AddType(name:Any, type:Any) -> Unit
```

## 參數

- `name` — 引號中所需的字串是您的類型名稱。邊緣空間被刪除，大小寫並不重要："Bandage" 和 "bandage" 是一個條目。空字串、數字名稱、單字 any、字元 |和控製字元是禁止的。這是一個參數值，而不是新變數或 UO 指令：後續呼叫也需要引號。
- `type` — 選配 Integer 0..65535：Graphic/type，例如 0x0E21 或 3617。帶有十進制/十六進制數字的字串或已保存類型的名稱是可接受的；後者複製其當前號碼，不會在名稱之間創建連接。不接受 0x40001001 形式的 ID、負數、分數和未知名稱。如果沒有參數，則會出現選擇遊標：按一下載入的項目，包括容器內部或 mobile。所選對象的Graphic被保存；地面和靜電瓷磚不適合。

## 傳回值

Unit - 沒有回傳值。單獨寫一行，不含 VAR result = 且不與 True/1 比較。此指令不傳回所選的 type、serial 或成功標誌。用滑鼠取消時，保留舊條目；如果之前沒有名稱，則它仍然是未定義的。下一行腳本在正常取消後運行，因此假設使用者確實選擇了新項目，則不會自動觸發該操作。

## 行為

- 形式 AddType(name, type) 立即儲存數字，無需遊標，也無需網路操作。具有相同名稱的重複會取代其類型。錯誤的值不會破壞先前的條目。表格AddType(name)等待選擇；Esc，用另一個操作替換遊標，或不適當的目標使條目保持不變。強制停止腳本會中斷等待並僅釋放屬於它的遊標。
- 類型名稱與 AddObject 分開：同一個字可在 FindType 中表示 type，在 UseObject 中表示 serial。 AddType("supply", 0x0E21) 本身並不會讓 UseObject("supply") 有效。對於特定項目，使用AddObject/GetSerial；對於一系列產品 - AddType 和參數 type。
- 名稱在參數中解析 type 在 FindType （所有形式）， FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround 和 WaitTargetObjectType。 In型掩模 GetMobiles/FindAnyType/WaitTarget 您可以透過 | 組合名稱或陣列；規則 notoriety 保持分離。字 human/near 和其他過濾器 FindMobile 不被覆蓋。
- 也支援圖形選項 MassMove, MassPriceMove, AllPrice, MoveItems, AddIgnoreList/DeleteIgnoreList, SetBadObject, WaitTargetTile， 滿的 Target, GetStaticArt 和 Morph。這不能取代任何數字參數：數量、價格、顏色、圖層、座標、距離、 serial 和 Basic GetType 不要閱讀此表。 Wildcard -1 和 0xFFFF 在搜尋命令中，它們保留自己的含義； AddType 不改變搜尋條件。
- 僅儲存 Graphic，沒有顏色、數量、容器、項目名稱、圖層或屬性。同一類型不同顏色的兩個商品在搜尋時需要單獨的 color。該條目並不確認該項目目前存在、可用，或伺服器將允許該操作。
- 在客戶端中，該表引用該設定檔的目前狀態Basic，並包含在設定檔的正常保存中。新的乾淨的個人資料不會收到其他人的名字。這些名稱可供使用此狀態的腳本使用；同時讀寫時字典受到保護。帶有編號的正確舊條目 AddType 會自動轉移；舊的僅名稱條目不包含所選的 type，因此無法恢復。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteLegacyManualAlias

精確處理 AddType 中的一兩個位置並將其傳送到 AddType。

命令返回Unit；不再將未使用的行加入公共清單。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. AddType

檢查字串 name。在第二種形式中，它允許一個號碼/現成的名稱；第一個要求 IApiTypeSelectionBridge.SelectType。

僅在正確的值或選擇後儲存條目。取消不會刪除先前的Graphic。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddType`.

#### 3. SelectType

將 SelectObject 與屬於請求的遊標一起使用。讀取遊戲流上所選活動物件 Entity 的 Graphic。

返回 nullable Integer：Graphic 或無選擇。這是內部結果，而不是 UO.AddType 結果。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SelectType`.

#### 4. ResolveType

在特定參數中，type首先尋找state.Types中的字串名稱，否則使用數字轉換。

返回 Graphic。不改變一般的數位轉換、serial和Basic功能。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveType`.

#### 5. ParseTypeMask

允許在字串中使用 | 名稱和數組，然後套用現有的遮罩解析。

不將類型表與 notoriety 混合；未知遮罩不會變成所有物件的搜尋。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseTypeMask`.

名稱在圖形選項中解析，然後套用對應命令的正常規則。建立名稱並不執行遊戲操作。


## 範例

### 撿起發現的一疊金子

```vb
SUB Main()
    # 這個名稱指的是所有此類堆疊的類型，而不僅僅是一個 ID。
    UO.AddType("gold_stack", 0x0EED)
    VAR item = UO.FindType("gold_stack", -1, "ground", 2)
    IF item = "" THEN
        UO.Print("No loaded gold stack within 2 tiles")
        RETURN
    END IF
    # 0表示整個堆疊；搜尋結果是特定的serial。
    VAR moved = UO.MoveItem(item, 0, "backpack")
    IF moved = 0 THEN
        UO.Print("Move request failed")
    END IF
END SUB
```

**參數與執行說明:**

- gold_stack——姓名；0x0EED - Graphic 金色。 FindType：-1 - 任何顏色，ground - 地球，2 - 搜尋半徑。傳回字串 serial 或空字串。
- MoveItem 接收找到的 serial，整個堆疊的 0，以及 backpack 作為目的地。這是一堆，而不是半徑內的所有堆疊。轉帳的可用性和實際結果取決於伺服器；類型定義本身不攜帶任何內容。

### 僅當您的健康狀況不佳時才使用繃帶

```vb
SUB Main()
    UO.AddType("bandage", "0x0E21")
    IF UO.Life() >= UO.MaxHP() THEN
        RETURN
    END IF
    VAR bandage = UO.FindType("bandage", -1, "backpack", -1, TRUE)
    IF bandage = "" THEN
        UO.Print("No loaded bandages in backpack")
        RETURN
    END IF
    # 首先輪到self，然後使用找到的物品。
    UO.WaitTargetObject("self")
    UO.UseObject(bandage)
END SUB
```

**參數與執行說明:**

- 字串編號 0x0E21 儲存為 Integer Graphic。 Life/MaxHP 比較 HP 字元。 FindType 遞歸查找背包中任意顏色；-1 到 distance 使用標準搜尋行為。
- self是應用的目的，FindType之後的bandage是變量，serial。目標的隊列在使用該項目之前準備好。腳本發送用法，並不斷言處理已經完成；計時器/治療規則取決於伺服器。

### 將您的工具分配給滑鼠，將其作為單獨的流程應用

```vb
SUB Main()
    # 這裡唯一的設定是點擊容器中的工具。
    # Esc 保留相同的賦值；沒有自動操作。
    UO.AddType("my_tool")
END SUB

SUB UseSavedTool()
    # 成功設定my_tool後單獨運行。
    VAR used = UO.UseType("my_tool", -1, "backpack")
    IF used = 0 THEN
        UO.Print("No matching loaded tool in backpack")
    END IF
END SUB
```

**參數與執行說明:**

- Main 只列出 name，因此遊標開啟。保存的是工具類型，而不是 ID 和顏色。 UseSavedTool 是一個普通的獨立程式 BASIC，不是內建指令。
- UseType 在背包中搜尋任意顏色的已儲存類型的實例並使用它；如果缺失，則傳回 Integer serial 或 0。如果該名稱從未定義過，則這是一個參數錯誤，而不是 0 的結果。取消賦值後，Main 不會呼叫 UseSavedTool。

---

[ru](API-UO-AddType) · [en](API-UO-AddType-en) · [uk](API-UO-AddType-uk) · [de](API-UO-AddType-de) · [fr](API-UO-AddType-fr) · [it](API-UO-AddType-it) · [es](API-UO-AddType-es) · [zh-tw](API-UO-AddType-zh-tw) · [ja](API-UO-AddType-ja) · [ko](API-UO-AddType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
