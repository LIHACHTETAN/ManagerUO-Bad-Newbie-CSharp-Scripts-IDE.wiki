# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除一個命名搜尋集或目前 runtime 的所有 AddFindList 集的定義。在重新配置過濾器之前使用，以防止規則堆積。

## 完整語法

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## 參數

- `list` — 規則集的名稱，例如 "loot"。傳遞不帶 | 的字串：此字元用作記錄內的分隔符號。該名稱不區分大小寫。這不是 serial 容器或找到的項目陣列。如果缺少參數，則刪除該 runtime 中的所有 AddFindList 定義。

## 傳回值

Unit：無回傳值。不要將呼叫指派給變量，也不要針對 TRUE/1 對其進行測試。定義的狀態可以透過 UO.InfoFindList() 推斷；搜尋本身是透過 UO.FindList() 單獨啟動的。

## 行為

- 定義位於給定腳本狀態 runtime 中。獨立其他runtime有自己的一套；關閉 IDE 視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的設備，請先呼叫 ClearFindList("name")。變更定義不會清除已收到的 FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字 0x0EED 儲存為 "3821"，字串 "0x0EED" 儲存為 "0x0EED"。搜尋將兩個選項轉換為數字，DeleteFindList 精確比較已儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。
- 不存在的名稱是安全的：不會刪除任何內容。此指令不會刪除遊戲項目、清除 Ignore 或取消移動。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. RegisterLegacyManualAliases

註冊參數的名稱和有效數量。

該命令的所有形式都會傳回 Unit。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

不含參數，執行整個群組的Clear； with list 刪除具有符合第一個欄位的行。

與目前runtime的state.LegacyLists中的AddFindList組搭配使用；不傳送遊戲資料包。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

下面的範例顯示了定義的實際使用。內部名稱 C# 不會從 BASIC 呼叫。


## 範例

### 重新配置一套

```vb
SUB BuildLoot()
    # 僅清除我們的集合可以防止再次呼叫時出現重複。
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # 第二次呼叫將取代相同的規則，而不是增加兩個以上的規則。
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**參數與執行說明:**

- 在BuildLoot內部，只有loot被清除。該腳本的其他命名集將被保留。

### 更換季節性套裝，保留備用

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # 比較名稱時不區分大小寫； reserve 已儲存。
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**參數與執行說明:**

- SEASON 暫存器並不重要。 reserve 仍然存在；season 現在只有新的 type/hue。清理後，首先新增記錄，然後允許按名稱搜尋。

### 新腳本模式之前完全重置

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # 沒有爭論：故意刪除兩組。
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**參數與執行說明:**

- ClearFindList() 影響目前 runtime 的所有定義，因此自命名形式通常更適合庫過程。

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
