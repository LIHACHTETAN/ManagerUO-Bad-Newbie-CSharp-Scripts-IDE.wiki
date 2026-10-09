# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除與指定前綴 list、list/type 或 list/type/color 相符的所有定義。允許您刪除一種類型的項目或特定的 hue，同時保留其餘的設定規則。

## 完整語法

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## 參數

- `list` — 規則集的名稱，例如 "loot"。傳遞不帶 | 的字串：此字元用作記錄內的分隔符號。該名稱不區分大小寫。這不是 serial 容器或找到的項目陣列。
- `type` — 物品的 Graphic/type 是 body mobile，而不是 serial。通常為Integer 0..65535，包括0x0EED；-1或0xFFFF在搜尋時表示任意type。為每個條目提供一個值。透過單獨的呼叫添加多種類型。刪除時，比較欄位文字；跳過會刪除所有名稱條目。
- `color` — 物件/主體的 Hue，而不是 RGB。 Integer 0..65535; 0 - 常規 hue 0、-1 或 0xFFFF - 任何。在AddFindList中，省略color表示搜尋時任意hue。對於刪除，這是一個文字字段，而不是 wildcard：-1 僅刪除明確保存 -1 的記錄。跳過 color 將刪除所有 list/type 條目，無論 hue 為何。

## 傳回值

Unit：無回傳值。不要將呼叫指派給變量，也不要針對 TRUE/1 對其進行測試。定義的狀態可以透過 UO.InfoFindList() 推斷；搜尋本身是透過 UO.FindList() 單獨啟動的。

## 行為

- 定義位於給定腳本狀態 runtime 中。獨立其他runtime有自己的一套；關閉 IDE 視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的設備，請先呼叫 ClearFindList("name")。變更定義不會清除已收到的 FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字 0x0EED 儲存為 "3821"，字串 "0x0EED" 儲存為 "0x0EED"。搜尋將兩個選項轉換為數字，DeleteFindList 精確比較已儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。
- DeleteFindList(list,type,-1) 不刪除二參數記錄 AddFindList(list,type)：它沒有第三個欄位。匹配的重複項全部刪除；不存在的匹配不會改變任何事情。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteLegacyManualAlias

在分支 deletefindlist 中，為群組 AddFindList 呼叫 RemoveAll。

不影響最後的搜尋結果。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

按 | 分割已儲存的條目並比較與傳遞的參數一樣多的第一個欄位。

不區分大小寫的字串比較；數字表示未標準化。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

規則被刪除，沒有找到物件；移動物品需要單獨的呼叫。


## 範例

### 消除所有相同類型的顏色

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # loot 仍為 0x0F7A；依名稱搜尋仍然有效。
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**參數與執行說明:**

- 兩個參數刪除兩個黃金條目：任何 hue 和 hue 0x0044。

### 僅刪除一個 hue

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # 我們只刪除規則 hue 0x0044，保留規則 hue 0。
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**參數與執行說明:**

- 三個參數：colors、graphic 金、特定 hue。只剩下hue 0。在其他集合中，此類 graphic 不會被刪除。

### 刪除整個集合並建立替換集合

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # 我們不再叫FindList("old")：這已經是個未知的名字了。
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**參數與執行說明:**

- 一個參數將刪除所有 old 條目。如果規則是由 "0x0190" 行指定的，則刪除同一行的規則或按名稱刪除該集。

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
