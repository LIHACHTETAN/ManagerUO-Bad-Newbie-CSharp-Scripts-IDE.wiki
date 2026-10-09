# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將已儲存的 AddFindList 定義輸出到客戶端的本機日誌。用於新增或刪除規則後檢查名稱、順序、type 和 hue。不顯示在世界上發現的物體。

## 完整語法

```text
UO.InfoFindList() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit：無回傳值。不要將呼叫指派給變量，也不要針對 TRUE/1 對其進行測試。定義的狀態可以透過 UO.InfoFindList() 推斷；搜尋本身是透過 UO.FindList() 單獨啟動的。

## 行為

- 不接受爭論；將當前 runtime 的所有組打印在一行上。
- 如果使用兩個參數呼叫 AddFindList，則條目 list|type|color 沒有顏色。 " | " 用於記錄之間。數字文字以十進位文字顯示；此順序對應於加法。
- 不運行 FindList 且不更改 FindItem/FindCount。對於空存儲，將空字串傳遞到訊息通道；這不是一個明確的「列表為空」訊息。
- 定義位於給定腳本狀態 runtime 中。獨立其他runtime有自己的一套；關閉 IDE 視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的設備，請先呼叫 ClearFindList("name")。變更定義不會清除已收到的 FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字 0x0EED 儲存為 "3821"，字串 "0x0EED" 儲存為 "0x0EED"。搜尋將兩個選項轉換為數字，DeleteFindList 精確比較已儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteLegacyManualAlias

連接組 AddFindList 到 " | " 的已儲存行。

收到的文字被傳送到SystemMessage。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

透過 bridge.Print 和 systemMessageColor 發送文字。

FontColor 由另一個指令 UO.UOAMessage 使用。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

對於搜尋結果的機器處理，請使用 GetFoundItems 而不是 InfoFindList 文字解析。


## 範例

### 檢查已建立的規則

```vb
SUB BuildLoot()
    # 僅清除我們的集合可以防止再次呼叫時出現重複。
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**參數與執行說明:**

- 為此設定行 loot|3821|-1 | loot|3962|-1：3821 = 0x0EED，3962 = 0x0F7A。這是找到的物品的 type，而不是 serial。

### 比較刪除前後的定義

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # 定義是從這裡衍生出來的，即使世界上沒有這樣的東西。
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**參數與執行說明:**

- 輸出 Before/After 可讓您看到僅刪除了一種顏色；其他命名集（如果存在）也會顯示。

### 區分規則與事物的實際存在

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # 首先是規則的說明，然後在背包裡單獨搜尋。
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**參數與執行說明:**

- 線 stock|3821 的存在證實了該規則，但黃金的存在則不然。成功搜尋後將讀取數量 serial 和單位總和。

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
