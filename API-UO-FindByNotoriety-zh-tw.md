# UO.FindByNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

尋找具有指定狀態之一 notoriety 的最接近的其他字元/NPC。當您需要先選擇敵人、盟友或觀察目標，然後再分別決定是攻擊還是跟隨它時，這很有用。

## 完整語法

```text
UO.FindByNotoriety(distance:Any, notoriety:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any, notoriety31:Any) -> Integer
```

## 參數

- `distance` — 單元格中的水平半徑包括：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用 UO.FindDistance() 而不是無限搜尋。 0 離開相同的單元 X/Y。不是路線的長度；此參數不檢查障礙物和地板。
- `notoriety` — 從伺服器收到的角色態度狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable。數字表示一種狀態； "5|6" 或數字數組 - 以上任何一種。這不是衣服的顏色或班級的顏色。負數（通常 -1), 0xFFFF, "any"、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇 Enemy，並且不會自動任何 NPC/怪物;實際值取決於伺服器。多個值組合為 OR： 數字 5， 線 "5|6" 或數字/數字字串的平面數組。您可以混合平面數組和單一參數。值的順序不優先。排除非數字標記；完全錯誤的遮罩什麼也找不到。嵌套數組不是數字，會被視為無效元素而被忽略；不支援多維遮罩。
- `notoriety2` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety3` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety4` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety5` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety6` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety7` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety8` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety9` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety10` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety11` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety12` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety13` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety14` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety15` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety16` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety17` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety18` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety19` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety20` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety21` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety22` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety23` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety24` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety25` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety26` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety27` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety28` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety29` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety30` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `notoriety31` — 可選附加面罩notoriety；與 notoriety 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。

## 傳回值

Integer — serial 已選擇 mobile 或者 0，如果沒有合適的。這 ID， 不是 graphic/type，找到的物體數量或 TRUE/FALSE： 使用 IF found <> 0 THEN， 不是 found = TRUE。成立 ID 可以轉讓 UO.AddObject, UO.Attack 或者 UO.Follow，但是每個遊戲動作都是單獨調用的。

## 行為

- 搜尋僅讀取客戶端已經下載的mobiles；已銷毀的記錄和 Ignore 被排除在外。呼叫本身不開啟target，不攻擊，不去目標，也不向伺服器請求遠端物件。
- 距離是幾何max(abs(dx),abs(dy))，而不是路線長度。鄰近並不能保證沒有牆壁或可以到達另一層樓。返回時情況可能會改變。
- 生命、隱身和視線不會自動檢查。如果它們很重要，請將 GetMobiles 與 aliveOnly/visibleOnly 或您自己的支票一起使用。伺服器的 Enemy 狀態並不使任何 NPC 符合資格。
- 不更改 FindItem、FindCount 或 GetFoundItems。這些欄位可能包含先前其他命令的結果：直接使用傳回的 ID。
- 至少有兩個參數：distance、notoriety。最大 32：半徑和遮罩的最大 31。對於更多值，請將平面數組作為一個參數傳遞。刪除過濾器：分別為-1/any/0xFFFF/空字串或空數組。如果特定代碼彼此相鄰列出，則它們保留限制。
- 不包括 self。符合UO.FindVertical()作為差值Z的極限；此指令中沒有maxZ參數。在相等的情況下，請始終選擇最接近的一個 - 較小的 serial。 notoriety之後的參數還是notoriety，而不是nearest，也不是body。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. RegisterCompactSearchApi

記錄參數和參數名稱的確切數量。

選項不會成為具有相似名稱的另一個命令的選項。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindFilteredMobileSerial

準備請求掩碼和約束。

傳回第一個符合的 serial 或 Integer 0。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

#### 3. ParseIntMask

將標量和平面遮罩元素轉換為一組整數。

完全錯誤的遮罩會收到不匹配標記；嵌套數組不會變成 0。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

連接傳遞的平面數組的各個參數和元素。

第一個 distance 不包含在遮罩中。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. FilterMobiles

消除 self/Ignore，檢查距離、Z 和允許的 notoriety。

將結果依照距離排序，則為serial；FindItem 未更新。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

範例展示了現成的程式和完整的使用者定義函數；內部 C# 方法不會與 BASIC 分開呼叫。


## 範例

### 選擇最近的目標並儲存其名稱

```vb
SUB Main()
    # 12 是半徑，5|6 是 Enemy 或 Murderer，而不是 body。
    VAR found = UO.FindByNotoriety(12, "5|6")
    IF found <> 0 THEN
        UO.AddObject("opponent", found)
        UO.Print("Selected: " + UO.GetName(found))
    END IF
END SUB
```

**參數與執行說明:**

- 保存的opponent以後可以使用；這個例子不攻擊。目前的 FindVertical 也適用，即使目標接近 X/Y。

### 數組中的狀態列表加上單獨的代碼

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 5
    VAR found = UO.FindByNotoriety(8, allowed, 6)
    # 這是一個單獨的遊戲動作，而不是搜尋的一部分。
    IF found <> 0 AndAlso NOT UO.IsDead(found) THEN
        UO.Attack(found)
    END IF
END SUB
```

**參數與執行說明:**

- allowed包含Enemy，單獨的6加入Murderer。狀態是組合的，而不是按優先順序排序的。此範例請求對發現的活體 mobile 進行攻擊；伺服器規則決定什麼是可接受的。

### 同高度全搜尋功能

```vb
SUB Main()
    VAR found = FindOpponentAtSameLevel(10)
    IF found <> 0 THEN
        UO.AddObject("same_level", found)
    END IF
END SUB

FUNCTION FindOpponentAtSameLevel(radius)
    # 我們保存這個runtime的設定並在搜尋後恢復它。
    VAR previous = UO.FindVertical()
    TRY
        UO.FindVertical(0)
        RETURN UO.FindByNotoriety(radius, "5|6")
    FINALLY
        UO.FindVertical(previous)
    END TRY
END FUNCTION
```

**參數與執行說明:**

- radius — 單元格中 X/Y 的半徑。 FindVertical(0)需要相同的Z；這不是地板或牆壁檢查。函數傳回ID/0，Finally儲存腳本其他部分的設定。

---

[ru](API-UO-FindByNotoriety) · [en](API-UO-FindByNotoriety-en) · [uk](API-UO-FindByNotoriety-uk) · [de](API-UO-FindByNotoriety-de) · [fr](API-UO-FindByNotoriety-fr) · [it](API-UO-FindByNotoriety-it) · [es](API-UO-FindByNotoriety-es) · [zh-tw](API-UO-FindByNotoriety-zh-tw) · [ja](API-UO-FindByNotoriety-ja) · [ko](API-UO-FindByNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
