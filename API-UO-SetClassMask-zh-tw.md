# UO.SetClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

建立 classMask 的自訂裝置類別或將其替換為 UO.AttackNearest。你選擇一個名字和graphic/type的東西；不需要內建職位名稱。

## 完整語法

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

## 參數

- `name` — 包含您姓名的非空字串，例如 "DTMH"、「my_group", "archer_with_shield」。大小寫並不重要，邊緣周圍的空間被刪除。 | , ;禁止：這些是優先權分隔符號。 any/all/-1 保留用於停用過濾器。
- `required` — 一個 type，一組替代項的平面數組或一組強制組。每組都是type或平面陣列。每組至少需要一件東西；不允許空的必需組。每個 type 都是一個 Integer/數字/hex 字串 1..65534。不接受比組數組更深的嵌套。這是graphic的東西，不是serial也不是body的人物。
- `forbidden` — 可選的 type 或非法類型的平面數組。預設沒有違禁物品；也允許使用空數組。如果佩戴任何此類物品，則該規則不符。邊界相同1..65534；這裡不接受-1/any。完全禁止強制組的所有替代方案是不可能的。

## 傳回值

Integer 1 - 規則已檢查並記錄。無效的類型/名稱/空的所需群組/不一致會導致腳本錯誤，該錯誤可以被 TRY/CATCH 捕獲；先前的規則仍然存在。不傳回 serial 或找到的字符，不發動攻擊。

## 行為

- 該名稱是自訂標籤，而不是伺服器職業。您可以將規則命名為 DTMH、my_group 或任何其他單字。引擎不會透過角色名稱確定伺服器上的技能/等級。
- 在 required 中，一個 type 或平面陣列至少表示清單中的一項。一組組意味著：每個組中至少需要一件東西。例如，[皮革，法杖]需要皮革和法杖。這是一組替代品，並不要求穿著列出的整個衣櫃。
- forbidden 中的任何裝備物品都會將該角色排除在此規則之外，即使 required 已完成。皮加禁chain不通過皮規則。其他規則仍在測試中。
- 僅考慮穿在 1..24 層上的裝載物品，背包 21 除外。背包/胸部、坐騎25、商店26..28和銀行29的內容不被視為服裝。比較graphic/type；serial、名字和hue的東西這裡不使用。
- 如果沒有載入適當的設備，則清單不符。如果伺服器尚未傳送設備，則本機資料中不存在禁止項並不能證明其在伺服器上不存在。客戶端不會猜測隱藏資料。
- 規則屬於一個runtime腳本，包括其函數和Include；不會轉移到其他獨立啟動，也不會保存在設定檔中。再次開始時，請重新定義它們，例如透過常規設定流程。重複SetClassMask會取代同名規則，只有在新資料經過充分驗證後。
- 數組在註冊期間被複製。更改原始陣列不會更改規則：重複 SetClassMask。多個符合規則依照classMask中名字的順序解析。沒有標準的服務生服裝桌。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ReadClassName

檢查名稱和保留分隔符號。

沒有固定職業字典。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadClassName`.

#### 2. ReadEquipmentGroup

檢查類型並建立單獨的集合 graphic。

腳本數組被呼叫後不會改變規則。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadEquipmentGroup`.

#### 3. SetClassMask

檢查不一致並自動取代字典鎖定下的規則。

返回1；如果有錯誤，則無法更換。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SetClassMask`.

規則儲存在 InjectionApiUO 實例中，沒有網路封包，也沒有記錄設定檔設定。


## 範例

### DTMH：沒有chain的自己的皮膚

```vb
FUNCTION Gear(ParamArray values())
    # 傳回傳遞值的數組，無需在遊戲中搜尋。
    RETURN values
END FUNCTION

SUB Main()
    VAR myLeather = Gear(0x13C4, 0x13C7)
    VAR forbiddenChain = Gear(0x13BF, 0x13C0)
    # 任何一件列出的皮革製品；沒有一個 chain 受到禁令。
    UO.SetClassMask("DTMH", myLeather, forbiddenChain)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("leather_enemy", enemy)
    END IF
END SUB
```

**參數與執行說明:**

- DTMH - 只是你的名字。 myLeather/forbiddenChain中的值是範例：用您伺服器的真實graphic取代/補充。平面列表意味著 OR，而不是完整的集合。

### 你的名字、你的物品和攻擊順序

```vb
FUNCTION Gear(ParamArray values())
    # 傳回傳遞值的數組，無需在遊戲中搜尋。
    RETURN values
END FUNCTION

SUB Main()
    # 近似值 graphic/type。使用 Info/GetType 檢查您的物品。
    # 此清單僅包含您允許的類型，這些不是 serial 項目。
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH：leather 中的一項和 staves 中的一項；禁止 chain。
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # 獵人：bows 中的一件物品；我們不限制其他事情。
    UO.SetClassMask("охотник", bows)
    # 重：至少一件列出的板件。
    UO.SetClassMask("тяжёлый", plate)

    VAR notoriety = "5|6"     # Enemy 或 Murderer。
    VAR distance = 12         # 最多 12 電池 X/Y（含）。
    VAR body = -1             # 任何身體，不只是 human。
    VAR maxZ = 8              # 高度差不大於8單位Z。
    VAR nearest = true        # 最近的 INSIDE 第一個可用類別。
    VAR color = -1            # 任何hue的身體，hue的衣服都不會被過濾。
    VAR classMask = "DTMH|тяжёлый|охотник"
    VAR aliveOnly = true      # 我們淘汰了死去的mobiles。
    VAR visibleOnly = true    # 對客戶端可見；這不是CheckLOS。
    VAR enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)
    IF enemy = 0 THEN
        UO.Print("No matching enemy; no attack sent")
        RETURN
    END IF
    # AttackNearest已經將目標傳送給攻擊處理程序；不需要第二個 Attack。
    UO.AddObject("selected_enemy", enemy)
END SUB
```

**參數與執行說明:**

- 首先選擇DTMH；只有如果沒有合適的DTMH-重，那麼獵人。 10 單元上的 DTMH 優先於 2 單元上的重型。若要反轉順序，請變更行 classMask。在兩個 DTMH 中，選擇最接近的一個。
- Gear是完全縮減的使用者函數BASIC，而不是單獨的指令UO。 Gear（leather，staves）中的兩個陣列形成兩個所需的群組。 leather 增加了該類型，擴展了替代方案；不需要穿兩件皮革製品。

### 透過 DIM 提供全套所需類型

```vb
SUB Main()
    # 兩個不同的組別：您必須同時佩戴列出的兩種類型。
    DIM required[1]
    DIM torso[0]
    DIM weapon[0]
    torso[0] = 0x13C4
    weapon[0] = 0x0DF0
    required[0] = torso
    required[1] = weapon
    UO.SetClassMask("мой_комплект", required)
    # 背包裡的東西不合適。 Hue的事情沒有考慮到。
    VAR enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("outfit_enemy", enemy)
    END IF
END SUB
```

**參數與執行說明:**

- DIM required[1] 建立兩個索引為 0 和 1 的元素。兩個嵌套組需要torso AND weapon；平坦 [torsoType,weaponType] 意味著 torso 或 weapon。

### 下次攻擊前先按照規則換衣服

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 0x13B2
    UO.SetClassMask("приоритетный", allowed)
    # 現在我們想要尋找另一個 graphic：僅更改陣列是不夠的。
    allowed[0] = 0x0F50
    UO.SetClassMask("приоритетный", allowed)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("updated_outfit", enemy)
    END IF
END SUB
```

**參數與執行說明:**

- 重新註冊會替換規則的副本。舊名稱保持不變，因此無需重寫優先級行。

---

[ru](API-UO-SetClassMask) · [en](API-UO-SetClassMask-en) · [uk](API-UO-SetClassMask-uk) · [de](API-UO-SetClassMask-de) · [fr](API-UO-SetClassMask-fr) · [it](API-UO-SetClassMask-it) · [es](API-UO-SetClassMask-es) · [zh-tw](API-UO-SetClassMask-zh-tw) · [ja](API-UO-SetClassMask-ja) · [ko](API-UO-SetClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
