# UO.FindMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用聯合字串過濾器尋找一個最接近的載入角色/生物。球員本人被排除在外。

## 完整語法

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
```

## 參數

- `stateFilter` — 通常為all/alive/dead；選修的。實作中的所有參數都是過濾字串，因此可以在一個參數中組合多個單字。
- `rangeFilter` — 通常為 all / near (0..4) / medium (5..9) / far（從 10 到總半徑）。此位置不接受數字半徑；一般限值透過UO.FindDistance(value)變化。
- `verticalFilter` — all / above / below。 above：candidate.Z > self.Z，below：candidate.Z < self.Z。這不是下限或數值公差 Z。
- `directionOrKind` — 具有四個參數的形式的第四個位置：all、north/south/east/west 或 human/npc/mob。可以是複合字串。
- `directionFilter` — 具有五個參數的形式的第四個位置：all 或比較 X/Y north/south/east/west。這是相對於self的位置，而不是視圖的方向。
- `kindFilter` — 第五位：all / human / npc / mob。 human 包括男性和女性身體：0x0190 - 男性-人類，0x0191 - 女性-人類，以及標準的精靈/石像鬼和幽靈身體。完整列表：[human](API-human)。 npc - IsNpc 和 human; mob - IsNpc 而不是 human。不接受 monster 和 female 字樣。

## 傳回值

Integer：mobile 之一的 serial，如果沒有匹配，則為 0。這不是一個數量，不是一個數組，不是 type 也不是 Boolean。檢查 found <> 0 表示有結果；比較 found = TRUE 會將 ID 與 1 進行比較，此處不正確。

## 行為

- 適用於 UO.FindMobile：0 到 5 參數。缺少的尾部參數是 all。每個參數可以包含一個單字或多個單詞，以空格、製表符、逗號、分號、| 分隔。或+。所有條件透過AND組合；符號|這裡並不是指OR。
- 搜尋僅查看載入的 mobiles，排除 self 並將距離限制為 max(1, UO.FindDistance())。依照規則max(abs(dx),abs(dy))測量距離；對角線的正方形算 1。對於移動物體，距離可以考慮步數佇列，X/Y/Z 比較讀取目前座標。
- 從合適的中選擇最接近的；等距離時 - 較小的 serial。返回 Integer、serial 或 0，而不是 true/false、計數或陣列。
- UO.FindMobile 不會改變 FindItem/FindCount/GetFoundItems，不適用 Ignore 和 UO.FindVertical，且不檢查可見性、通過性或視線。它不會移動、選擇 target 或載入遠端物件。
- 數字半徑/Z/方向、字 monster、northeast、northwest、southeast、southwest 不是過濾器。檢查候選詞時，未知單字會導致錯誤；若無候選人，本節可不執行。對於對角線區域，組合north east等；對於數值驗證，請使用找到的物件的屬性或 UO.GetMobiles()。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. AddFilterValue

讀取不含括號的 bare 名稱的暫存器。

返回 String，名稱以小寫形式書寫。這是一個選擇器字串，而不是要運行的過程。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. FindMobile

使用值 all 補全缺失的參數；取得清單 mobiles，座標 self 和 FindDistance。

消除 self 和超出水平邊界的候選者。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

#### 3. ExpandMobileFilters

使用支援的分隔符分割字串。

空字串被替換為 all。傳回一個單字序列來測試一個候選者。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExpandMobileFilters`.

#### 4. MatchesMobileFilters

檢查狀況、距離、Z、X/Y 和車身類型。

每個候選人必須滿足所有的單字。 above/below嚴格比較高度，near/medium/far有固定邊界。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MatchesMobileFilters`.

#### 5. FindMobile

FindMobile 使用標準排序 LINQ 依距離排序，ThenBy 依 serial 排序。

FirstOrDefault 拿下第一個 serial。空樣品給出 Integer 0。這些是標準 C# 操作，而不是 BASIC 命令。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

搜尋順序可以在下面完整的 FindAndDescribe 幫助程式中看到。這是實際命令的自訂包裝器，而不是存取所有內部方法的承諾。


## 範例

### 搜尋並查看結果

```vb
SUB Main()
    # 物體的高度嚴格大於角色的Z。等於Z 是不合適的。
    VAR found = UO.FindMobile(all, all, above)
    IF found = 0 THEN
        UO.Print("No matching mobile")
        RETURN
    END IF
    # found 是 ID，而不是 graphic/type，也不是布林值。
    UO.Print("ID: " + CStr(found) + " | Name: " + UO.GetName(found))
    UO.Print("Z: " + CStr(UO.GetZ(found)) + " | Self Z: " + CStr(UO.GetZ(self)))
END SUB
```

**參數與執行說明:**

- 由all、all、above傳送：物體的高度嚴格大於角色的Z。等於Z 是不合適的。
- 在讀取屬性之前處理 0。 Print 顯示ID、姓名和身高；沒有觸發任何遊戲動作。

### 將條件與時間半徑結合

```vb
SUB Main()
    # 半徑常用為FindMobile；儲存腳本設定。
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(18)
        VAR found = UO.FindMobile(alive, near, all, all, mob)
        IF found <> 0 THEN
            UO.Print("Match: " + CStr(found))
            UO.Print("Distance: " + CStr(UO.GetDistance(found)))
        ELSE
            UO.Print("No match in the loaded area")
        END IF
    FINALLY
        UO.FindDistance(previous)
    END TRY
END SUB
```

**參數與執行說明:**

- 18－外部限位；alive、near、all、all、mob 設定同時條件。 near 的範圍仍然是 4、medium - 5..9、far - 從 10 開始。
- Finally 在正常完成或處理錯誤時傳回先前的半徑。該腳本不會擴展世界載入。

### 複合過濾器功能齊全

```vb
SUB Main()
    # 空格透過 AND 連接條件。
    VAR id = FindAndDescribe("north east")
    UO.Print("Returned ID: " + CStr(id))
END SUB

FUNCTION FindAndDescribe(filters)
    # filters 是一個字串，例如 "north east"。
    VAR id = UO.FindMobile(filters)
    IF id = 0 THEN
        UO.Print("Nothing matched: " + filters)
        RETURN 0
    END IF
    UO.Print(UO.GetName(id) + " | " + CStr(id))
    RETURN id
END FUNCTION
```

**參數與執行說明:**

- 字串 "north east" 被傳送到 helper。這些是一個請求的多個條件，而不是針對不同目標的連續搜尋。
- FindAndDescribe 被完整聲明。它會傳回 ID/0 而不更改 target 或字元。

### 找到該生物並分別檢查準確的距離

```vb
SUB Main()
    # 此挑戰搜尋最近的活體非人類 NPC。
    VAR found = UO.FindMobile(alive, all, all, all, mob)
    IF found = 0 THEN
        UO.Print("No loaded creature")
        RETURN
    END IF
    # 數字 2 是條件 BASIC，而不是字串過濾器 FindMobile。
    IF UO.GetDistance(found) <= 2 THEN
        UO.Print("Creature within two tiles: " + CStr(found))
    ELSE
        UO.Print("Nearest creature is farther away")
    END IF
END SUB
```

**參數與執行說明:**

- alive/all/all/all/mob - 五個支援的位置。獲得最接近的結果後檢查距離 2。
- 這樣的腳本不會檢查生物的路徑，也不會開始移動。

---

[ru](API-UO-FindMobile) · [en](API-UO-FindMobile-en) · [uk](API-UO-FindMobile-uk) · [de](API-UO-FindMobile-de) · [fr](API-UO-FindMobile-fr) · [it](API-UO-FindMobile-it) · [es](API-UO-FindMobile-es) · [zh-tw](API-UO-FindMobile-zh-tw) · [ja](API-UO-FindMobile-ja) · [ko](API-UO-FindMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
