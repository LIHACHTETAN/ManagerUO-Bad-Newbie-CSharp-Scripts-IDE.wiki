# UO.FindAnyType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

尋找與給定 graphic 實體之一最接近的載入 mobile。用於搜尋特定類型的生物。團隊不會尋找箱子中或地面上的物品：他們需要 FindType/FindList。

## 完整語法

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```

## 參數

- `distance` — 單元格中的水平半徑包括：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用 UO.FindDistance() 而不是無限搜尋。 0 離開相同的單元 X/Y。不是路線的長度；此參數不檢查障礙物和地板。
- `type` — Graphic 本體 mobile，不是 serial 也不是 graphic 專案。數字 0..65534 或 hex 字串，例如 0x003B。多個值組合為 OR：數字 5、字串 "5|6" 或數字/數字字串的平面數組。您可以混合平面數組和單一參數。值的順序不優先。排除非數字標記；完全錯誤的遮罩什麼也找不到。嵌套數組不是數字，會被視為無效元素而被忽略；不支援多維遮罩。
- `type2` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type3` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type4` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type5` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type6` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type7` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type8` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type9` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type10` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type11` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type12` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type13` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type14` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type15` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type16` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type17` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type18` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type19` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type20` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type21` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type22` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type23` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type24` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type25` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type26` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type27` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type28` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type29` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type30` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。
- `type31` — 可選附加面罩type；與 type 形狀相同。透過OR與前面的組合，不設定單獨的半徑、hue、Z或優先權。

## 傳回值

Integer — serial 已選擇 mobile 或者 0，如果沒有合適的。這 ID， 不是 graphic/type，找到的物體數量或 TRUE/FALSE： 使用 IF found <> 0 THEN， 不是 found = TRUE。成立 ID 可以轉讓 UO.AddObject, UO.Attack 或者 UO.Follow，但是每個遊戲動作都是單獨調用的。

## 行為

- 搜尋僅讀取客戶端已經下載的mobiles；已銷毀的記錄和 Ignore 被排除在外。呼叫本身不開啟target，不攻擊，不去目標，也不向伺服器請求遠端物件。
- 距離是幾何max(abs(dx),abs(dy))，而不是路線長度。鄰近並不能保證沒有牆壁或可以到達另一層樓。返回時情況可能會改變。
- 生命、隱身和視線不會自動檢查。如果它們很重要，請將 GetMobiles 與 aliveOnly/visibleOnly 或您自己的支票一起使用。伺服器的 Enemy 狀態並不使任何 NPC 符合資格。
- 不更改 FindItem、FindCount 或 GetFoundItems。這些欄位可能包含先前其他命令的結果：直接使用傳回的 ID。
- 從 2 到 32 參數：distance 和 31 遮罩 type。平面數組允許您傳遞更多值。 type 之後的每個後續值仍然是 body/type，而不是 hue 或 notoriety。
- 球隊沒有 Z、notoriety、球員種族或服裝類別過濾器。不排除Self：如果你自己的graphic包含在面具中，而self不在Ignore中，那麼你可以在0的距離處得到你自己的serial。
- 選擇最接近的一個；較小的 serial 也允許相同的距離。 -1/any/0xFFFF/沒有特定類型的空遮罩給出 0： 此指令需要至少一個明確 type。接近特定的 type wildcard 被忽略。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. RegisterCompactSearchApi

記錄參數和參數名稱的確切數量。

選項不會成為具有相似名稱的另一個命令的選項。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindAnyType

準備請求掩碼和約束。

傳回第一個符合的 serial 或 Integer 0。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindAnyType`.

#### 3. ParseIntMask

將標量和平面遮罩元素轉換為一組整數。

完全錯誤的遮罩會收到不匹配標記；嵌套數組不會變成 0。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

將各個平面遮罩擴展為單一值數組。

不建構對 body/hue；參數的數量受到註冊的限制。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. GetMobiles

傳回已載入的未刪除 mobiles 的 serial，包括 self。

FindAnyType 檢查 Ignore、半徑和 graphic，然後按距離和 serial 排序。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMobiles`.

範例展示了現成的程式和完整的使用者定義函數；內部 C# 方法不會與 BASIC 分開呼叫。


## 範例

### 保存距離最近的所需類型的生物

```vb
SUB Main()
    # 將伺服器生物身上的 0x003B 替換為 graphic。
    VAR creature = UO.FindAnyType(10, 0x003B)
    IF creature <> 0 THEN
        UO.AddObject("creature", creature)
        UO.Print("Distance: " + CStr(UO.GetDistance(creature)))
    END IF
END SUB
```

**參數與執行說明:**

- 0x003B - body，而不是 ID。返回具體找到的 mobile 的 creature - ID。團隊不檢查 Z、健康狀況或攻擊性。

### 視圖數組和附加視圖

```vb
SUB Main()
    DIM bodies[0]
    bodies[0] = 0x003B
    VAR creature = UO.FindAnyType(18, bodies, 0x000C)
    # 如果以後更換面罩，可保護您自己的 ID。
    IF creature <> 0 AndAlso creature <> ASC(UO.GetSerial("self"), 0) THEN
        UO.AddObject("observed_creature", creature)
    END IF
END SUB
```

**參數與執行說明:**

- bodies 和單獨的 0x000C 組合在一起。如果找到 self，本範例將直接跳過該操作；他並不是在尋找下一個候選人。若要在查詢本身中排除 self，請使用對應的 GetMobiles 過濾器。

### 返回到最近的所需視圖的距離

```vb
SUB Main()
    VAR distance = DistanceToBody(0x003B, 8)
    # -1在這裡是個幫助者，並不是FindAnyType的回報。
    IF distance >= 0 AndAlso distance <= 3 THEN
        UO.Print("Creature is within three cells")
    END IF
END SUB

FUNCTION DistanceToBody(body, radius)
    VAR found = UO.FindAnyType(radius, body)
    IF found = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(found)
END FUNCTION
```

**參數與執行說明:**

- body - graphic、radius - 搜尋限制 X/Y。助手返回距離或自身代碼-1；UO.FindAnyType 本身返回 serial 或 0。

---

[ru](API-UO-FindAnyType) · [en](API-UO-FindAnyType-en) · [uk](API-UO-FindAnyType-uk) · [de](API-UO-FindAnyType-de) · [fr](API-UO-FindAnyType-fr) · [it](API-UO-FindAnyType-it) · [es](API-UO-FindAnyType-es) · [zh-tw](API-UO-FindAnyType-zh-tw) · [ja](API-UO-FindAnyType-ja) · [ko](API-UO-FindAnyType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
