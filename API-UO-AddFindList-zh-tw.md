# UO.AddFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將規則 type/hue 加入到 UO.FindList 的命名集中。此集合可讓您重複搜尋多種類型的物件或物件mobiles，並按新增順序設定類型的優先順序。

## 完整語法

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```

## 參數

- `list` — 規則集的名稱，例如 "loot"。傳遞不帶 | 的字串：此字元用作記錄內的分隔符號。該名稱不區分大小寫。這不是 serial 容器或找到的項目陣列。
- `type` — 物品的 Graphic/type 是 body mobile，而不是 serial。通常為Integer 0..65535，包括0x0EED；-1或0xFFFF在搜尋時表示任意type。為每個條目提供一個值。透過單獨的呼叫添加多種類型。
- `color` — 物件/主體的 Hue，而不是 RGB。 Integer 0..65535; 0 - 常規 hue 0、-1 或 0xFFFF - 任何。在AddFindList中，省略color表示搜尋時任意hue。

## 傳回值

Unit：無回傳值。不要將呼叫指派給變量，也不要針對 TRUE/1 對其進行測試。定義的狀態可以透過 UO.InfoFindList() 推斷；搜尋本身是透過 UO.FindList() 單獨啟動的。

## 行為

- 定義位於給定腳本狀態 runtime 中。獨立其他runtime有自己的一套；關閉 IDE 視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的設備，請先呼叫 ClearFindList("name")。變更定義不會清除已收到的 FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字 0x0EED 儲存為 "3821"，字串 "0x0EED" 儲存為 "0x0EED"。搜尋將兩個選項轉換為數字，DeleteFindList 精確比較已儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。
- 參數立即儲存；在 FindList 處檢查數字 type/hue。 AddFindList不會搜尋、攜帶物品或將serial新增至Ignore。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. RegisterLegacyManualAliases

註冊參數的名稱和有效數量。

該命令的所有形式都會傳回 Unit。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

在分支 addfindlist 中，透過 | 連接傳輸的欄位。並將該條目新增至清單的末尾。

與目前runtime的state.LegacyLists中的AddFindList組搭配使用；不傳送遊戲資料包。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

下面的範例顯示了定義的實際使用。內部名稱 C# 不會從 BASIC 呼叫。


## 範例

### 準備好自己的戰利品並獲得結果

```vb
SUB BuildLoot()
    # 僅清除我們的集合可以防止再次呼叫時出現重複。
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # ground：載入的世界物件；2：半徑，-1：任意notoriety。
    # FALSE：第一面金牌，然後第二枚type；maxZ=5; Ignore 有效。
    VAR first = UO.FindList("loot", ground, 2, -1, FALSE, 5, FALSE)
    IF first = "" THEN
        UO.Print("No matching loot nearby")
        RETURN
    END IF
    VAR items = UO.GetFoundItems()
    FOR EACH item IN items
        UO.Print(UO.GetName(item) + " | stack: " + CStr(UO.FindCount(item)))
    NEXT
END SUB
```

**參數與執行說明:**

- 0x0EED - 金色，0x0F7A - 該組中的第二個 graphic。如果伺服器資料不同，則替換graphics。上面給出了完整的 BuildLoot 過程。
- FindCount(item) 讀取特定堆疊的單元數；GetFoundItems 包含 distinct serial。此範例不執行任何傳輸。

### 僅搜尋背包中所需顏色的物品

```vb
SUB Main()
    UO.ClearFindList("colored")
    # 將 type 和 hue 替換為您的專案的值。
    UO.AddFindList("colored", 0x0EED, 0x0044)
    VAR first = UO.FindList("colored", "backpack")
    IF first <> "" THEN
        UO.AddObject("colored_item", first)
    END IF
END SUB
```

**參數與執行說明:**

- 0x0044 濾波器 hue；這不是serial。 backpack 搜尋背包中的直接內容。 AddObject 將選定的物件保存在該 runtime 中的名稱下。

### 身體類型和多個值 notoriety

```vb
SUB Main()
    UO.ClearFindList("watch")
    UO.AddFindList("watch", 0x0190)
    UO.AddFindList("watch", 0x0191)
    # TRUE：距離比兩個body的順序更重要。
    VAR nearby = UO.FindList("watch", ground, 12, "5|6", TRUE, 10)
    IF nearby <> "" THEN
        UO.AddObject("watched_mobile", nearby)
    END IF
END SUB
```

**參數與執行說明:**

- 在每個條目中，缺少的 color 表示任何 hue。 "5|6" 行允許兩個代碼 notoriety；此過濾器排除了常見的 Item。搜尋不會攻擊或發射Follow。

---

[ru](API-UO-AddFindList) · [en](API-UO-AddFindList-en) · [uk](API-UO-AddFindList-uk) · [de](API-UO-AddFindList-de) · [fr](API-UO-AddFindList-fr) · [it](API-UO-AddFindList-it) · [es](API-UO-AddFindList-es) · [zh-tw](API-UO-AddFindList-zh-tw) · [ja](API-UO-AddFindList-ja) · [ko](API-UO-AddFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
