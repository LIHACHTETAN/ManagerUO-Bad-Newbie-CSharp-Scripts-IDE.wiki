# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

尋找另一個 mobile、一個 body/type 以及允許的 notoriety。適合當你需要某種個性和正確態度的時候；高級形狀允許您限制半徑、高度和 hue。這只是一個物件選擇，而不是攻擊。

## 完整語法

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## 參數

- `type` — 一個數字體graphic或hex-字串；不是 serial，不是 type 所磨損的物品，也不是陣列。 0x0190 (400) - 男性人類，0x0191 (401) - 女性人類；這些是不同精確度的過濾器。兩個 body 需要單獨調用，或 GetMobiles 帶掩碼。 -1 或 0xFFFF - 任何主體。
- `notoriety` — 從伺服器收到的角色態度狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable。數字表示一種狀態； "5|6" 或數字數組 - 以上任何一種。這不是衣服的顏色或班級的顏色。負數（通常 -1), 0xFFFF, "any"、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇 Enemy，並且不會自動任何 NPC/怪物;實際值取決於伺服器。多個值組合為 OR： 數字 5， 線 "5|6" 或數字/數字字串的平面數組。您可以混合平面數組和單一參數。值的順序不優先。排除非數字標記；完全錯誤的遮罩什麼也找不到。嵌套數組不是數字，會被視為無效元素而被忽略；不支援多維遮罩。雙參數數字形式的特點：只有負碼才能停用過濾器，數字 0xFFFF 被認為是文字代碼，通常找不到任何人。
- `distance` — 單元格中的水平半徑包括：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用 UO.FindDistance() 而不是無限搜尋。 0 離開相同的單元 X/Y。不是路線的長度；此參數不檢查障礙物和地板。
- `nearest` — FALSE/0 預設：世界列表順序中的第一個匹配，不保證最接近或更小的 ID。 TRUE/1：最接近（如果相等）的較小 serial。
- `maxZ` — 最大限度 abs(Z 目標- Z 你的角色）包含在內，以單位為單位 Z 和平。這不是樓層或牢房的數量 X/Y. maxZ=4 在 Z 玩家 10 承認 Z 目標 6..14; 0 要求高度完全相同。預設/對於負數，它被採用 UO.FindVertical()。樓梯上平等 Z 可能會排除所需的目標。即使是很小的差異 Z 並不能證明該樓層的可用性。
- `color` — mobile本身的Hue：Integer或數字/hex字串。負數（預設為 -1）和 0xFFFF - 任何 hue； 0 正是 hue 0，而不是任何值。不是 notoriety 條帶的顏色或衣服的顏色。此參數不檢查所配戴物品的顏色。
- `container` — 預設不存在：世界。指定後，ground/"ground"/UO.Ground()、數位 0/1 以及 -1/"my" 可接受作為此特定指令中的相容世界名稱。顯式 serial 容器或 "backpack" 返回 0：容器內沒有 mobiles。不添加搜尋東西。

## 傳回值

Integer — serial 已選擇 mobile 或者 0，如果沒有合適的。這 ID， 不是 graphic/type，找到的物體數量或 TRUE/FALSE： 使用 IF found <> 0 THEN， 不是 found = TRUE。成立 ID 可以轉讓 UO.AddObject, UO.Attack 或者 UO.Follow，但是每個遊戲動作都是單獨調用的。

## 行為

- 搜尋僅讀取客戶端已經下載的mobiles；已銷毀的記錄和 Ignore 被排除在外。呼叫本身不開啟target，不攻擊，不去目標，也不向伺服器請求遠端物件。
- 距離是幾何max(abs(dx),abs(dy))，而不是路線長度。鄰近並不能保證沒有牆壁或可以到達另一層樓。返回時情況可能會改變。
- 生命、隱身和視線不會自動檢查。如果它們很重要，請將 GetMobiles 與 aliveOnly/visibleOnly 或您自己的支票一起使用。伺服器的 Enemy 狀態並不使任何 NPC 符合資格。
- 從 2 到 7 參數。要傳輸maxZ，您需要指定先前的distance和nearest。對於此指令中的多個 notoriety，請在第二個參數中使用單一 "5|6" 遮罩或平面數組；第三個參數是 distance，而不是第二個狀態。
- 形式上的一個重要區別：兩個 NUMERIC 參數 notoriety 呼叫 bridge.FindNotoriety，重置舊的 FindItem/FindCount/GetFoundItems 並記錄所有匹配。兩個 STRING/ARAY 參數以及任何帶有 3..7 參數的形式，僅傳回 ID，保留前面的 Find* 欄位。不要將 FindCount 讀取為擴充查詢的結果。
- 所有形式不包括self和Ignore，使用極限Z；即時/可見濾鏡且無視線。沒有匹配項返回 0。無法讀取 type/distance/maxZ/color 會導致轉換錯誤。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. RegisterCompactSearchApi

記錄參數和參數名稱的確切數量。

選項不會成為具有相似名稱的另一個命令的選項。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

準備請求掩碼和約束。

傳回第一個符合的 serial 或 Integer 0。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

將標量和平面遮罩元素轉換為一組整數。

完全錯誤的遮罩會收到不匹配標記；嵌套數組不會變成 0。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

對於兩個數字參數，notoriety 重置 Find* 並註冊所有匹配的 mobiles。

返回找到的第一個ID；考慮到 FindDistance 和 FindVertical。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

notoriety 字串/陣列或擴充形式使用 FilterMobiles 和可選排序規則。

返回 ID/0 而不更改總體 Find* 結果。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

範例展示了現成的程式和完整的使用者定義函數；內部 C# 方法不會與 BASIC 分開呼叫。


## 範例

### 數名男女Enemy

```vb
SUB Main()
    # 數字notoriety=5：每次呼叫都會重新填入Find*。
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # 我們在第二次搜尋之前保存第一個數量。
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**參數與執行說明:**

- 0x0190（400）是男性人體，0x0191（401）是女性人體。 5 - Enemy。每通電話由一個 body 接聽；此位置不支援字串 0x0190|0x0191。目前使用的是FindDistance/FindVertical。
- 第二次呼叫後，FindItem/FindCount/GetFoundItems 僅指女性身體；第一個數量儲存在 menCount 中。退回 man/woman - 第一個 serial 或 0，不是數量。具有此類機構的 NPC 也可以包含在結果中；鬼族和其他種族不包括在這兩個body中。

### 兩種限高狀態中較接近的一個

```vb
SUB Main()
    # 任意body；Enemy/Murderer；半徑12；最近的; |dZ|<=4。
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**參數與執行說明:**

- 第一個參數中的-1為任意body； -1 第六位 - 任意 hue。 ground——平安。 FindCount此表格後未更新；使用found。

### 第二個參數中的狀態數組

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # 此選項傳回 ID，但不會取代通用集 Find*。
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**參數與執行說明:**

- 該數組包含兩個代碼。缺少尾部參數意味著當前半徑/Z、nearest=FALSE 和任何 hue。這不是條目 UO.FindNotoriety(type,5,6)：其中 6 將是半徑。

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
