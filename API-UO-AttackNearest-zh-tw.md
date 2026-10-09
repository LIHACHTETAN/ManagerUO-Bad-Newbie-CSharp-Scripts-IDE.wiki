# UO.AttackNearest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

選擇一個合適的戰鬥目標並將其傳遞給攻擊處理程序。過濾器限制可接受的字元；自訂 classMask 設定設備和類別優先級，nearest — 類別內的選擇。

## 完整語法

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```

## 參數

- `notoriety` — 從伺服器收到的角色態度狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable。數字表示一種狀態； "5|6" 或數字數組 - 以上任何一種。這不是衣服的顏色或班級的顏色。負數（通常 -1), 0xFFFF, "any"、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇 Enemy，並且不會自動任何 NPC/怪物;實際值取決於伺服器。
- `distance` — 單元格中的水平半徑包括：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用 UO.FindDistance() 而不是無限搜尋。 0 離開相同的單元 X/Y。不是路線的長度；此參數不檢查障礙物和地板。
- `body` — Graphic角色的身體/NPC，而不是特定角色的ID，也不是所穿盔甲的type。數字、hex 字串、"0x0190|0x0191" 字串或數字陣列。 0x0190 (400) - 人類男性； 0x0191 (401) - 女性人類。面具將兩個身體結合在一起。此清單不會自動包含其他種族、幽靈或變形；【標準機構表】(human.md)。負數（預設為 -1）、0xFFFF、"any"、空字串或空數組 - 任何主體。沒有有效數字的未知文字會產生空結果。
- `maxZ` — 最大限度 abs(Z 目標- Z 你的角色）包含在內，以單位為單位 Z 和平。這不是樓層或牢房的數量 X/Y. maxZ=4 在 Z 玩家 10 承認 Z 目標 6..14; 0 要求高度完全相同。預設/對於負數，它被採用 UO.FindVertical()。樓梯上平等 Z 可能會排除所需的目標。即使是很小的差異 Z 並不能證明該樓層的可用性。
- `nearest` — true/1 預設為最接近的匹配字元；較小的 serial 允許相等的距離。 false/0 依照客戶端清單的順序保存第一個合適的對象，不選擇最遠的對象。對於 classMask，首先應用班級優先級，然後是班級內的距離。
- `color` — mobile本身的Hue：Integer或數字/hex字串。負數（預設為 -1）和 0xFFFF - 任何 hue； 0 正是 hue 0，而不是任何值。不是 notoriety 條帶的顏色或衣服的顏色。此參數不檢查所配戴物品的顏色。
- `classMask` — UO.SetClassMask 在同一腳本 runtime 中預先定義的規則名稱。例如「DTMH|獵人|備用」－從左到右優先；也允許使用字串陣列。任何名稱，大小寫都不重要。行分隔符號：|、逗號或;。清單中的任何未知名稱/空元素都會取消選擇整個選擇：結果 0，沒有攻擊。這不是數字位遮罩：7 並不意味著三個類別。缺少參數、-1、"-1"、"any"、"all" 或空字串會單獨停用類別過濾器。 Mage/Tank/Archer 不是內建的：如果不註冊此類規則，則不會有符合項目。
- `aliveOnly` — true/1 不包含 mobiles 和 IsDead != 0；false/0預設不加入此條件。不將HP與零進行比較，不搜索屍體物品，不保證目標被召喚後仍活著。
- `visibleOnly` — true/1依據ClassicUO目前狀態要求IsVisible=1；false/0預設不新增條件。這是載入物件對客戶端的可見性，而不是牆壁/視線檢查。對於幾何檢查，有一個帶有座標的單獨的 UO.CheckLOS；伺服器仍可能拒絕該操作。

## 傳回值

Integer - 所選mobile的serial，或當沒有適當的目標或classMask無效時為0。這不是 1/0 標誌，不是 body/type，也不是罷工的距離或確認。查看enemy <> 0; enemy = true 將 ID 與 1 進行比較，此處不正確。如果 ID 非零，ClassicUO 處理程序仍然可以顯示 Innocent 攻擊的確認；伺服器可能會拒絕該操作。

## 行為

- 本機搜尋：僅已下載的mobiles。考慮Ignore；self 被排除在外，支援它的命令中明確的 includeSelf=true 除外。容器和物品不是mobiles。
- 條件一起適用 (AND)。 body/notoriety 內的有效替代方案透過 OR 進行組合。搜尋不會更改 FindItem、FindCount 和 GetFoundItems。
- 在 body/notoriety 中，具有有效數字的遮罩恰好使用這些："any|5" 仍然將其限制為值 5。有效數字旁邊的空白/無效元素將被忽略。無限制，單獨轉讓-1。不要將此規則延續到 classMask：未知的類別名稱會拒絕整個清單。
- 團隊不會打開世界區域，不會跑向目標，也不檢查路線的通行性。在選擇和伺服器處理之間，世界的狀態可能會發生變化。
- true和1的傳輸對於標誌來說是等效的，false和0也是如此。其他非零數也轉換為true，但8/9不是單獨的模式；使用透明true/false。
- 該名稱是自訂標籤，而不是伺服器職業。您可以將規則命名為 DTMH、my_group 或任何其他單字。引擎不會透過角色名稱確定伺服器上的技能/等級。
- 在 required 中，一個 type 或平面陣列至少表示清單中的一項。一組組意味著：每個組中至少需要一件東西。例如，[皮革，法杖]需要皮革和法杖。這是一組替代品，並不要求穿著列出的整個衣櫃。
- forbidden 中的任何裝備物品都會將該角色排除在此規則之外，即使 required 已完成。皮加禁chain不通過皮規則。其他規則仍在測試中。
- 僅考慮穿在 1..24 層上的裝載物品，背包 21 除外。背包/胸部、坐騎25、商店26..28和銀行29的內容不被視為服裝。比較graphic/type；serial、名字和hue的東西這裡不使用。
- 如果沒有載入適當的設備，則清單不符。如果伺服器尚未傳送設備，則本機資料中不存在禁止項並不能證明其在伺服器上不存在。客戶端不會猜測隱藏資料。
- 規則屬於一個runtime腳本，包括其函數和Include；不會轉移到其他獨立啟動，也不會保存在設定檔中。再次開始時，請重新定義它們，例如透過常規設定流程。重複SetClassMask會取代同名規則，只有在新資料經過充分驗證後。
- 數組在註冊期間被複製。更改原始陣列不會更改規則：重複 SetClassMask。多個符合規則依照classMask中名字的順序解析。沒有標準的服務生服裝桌。
- 支援 1..9 位置參數。你可以跳過尾巴；要指定 classMask，您需要傳遞前六個參數。使用名為VAR查看各個位置的含義。
- 選擇一個目標並發送一次攻擊。這不是自動戰鬥循環。如果沒有classMask，則不執行裝置過濾和物品讀取。
- 首先是通用過濾器，然後是從左到右的優先級，然後是nearest。 nearest=false 仍然保留類別優先權，但在第一個符合類別中，它選擇客戶端清單中的第一個 mobile。
- 搜尋名稱/標題中的子字串的舊嘗試已被裝置規則取代。將此類腳本移至顯式 SetClassMask；角色的名字不再將他識別為特定類別。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. CompactAttackNearest

解析九個位置值及其預設值。

不創建自己的戰鬥循環。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactAttackNearest`.

#### 2. TryResolveClassRules

將所有名稱解析到規則快照中一次。未知名稱會拒絕整個清單。

不能用空過濾器取代或按名稱 mobile 搜尋。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `TryResolveClassRules`.

#### 3. FilterMobiles

不含 self/Ignore；檢查 distance、notoriety、body、maxZ、color、aliveOnly、visibleOnly。

過濾器應用到類別優先權。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 4. GetWornTypes

在遊戲串流上，透過一次調用，刪除 graphic 件磨損物品。

遍歷一件mobile的裝備，並不是世界上所有的物品；不向伺服器請求任何內容。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWornTypes`.

#### 5. SelectClassCandidate

考生一過：下級號，然後距離和serial。

無需對清單進行完全排序。當 nearest=false 時，儲存類別中的第一個。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SelectClassCandidate`.

#### 6. Attack

致電 GameActions.Attack，包括對潛在犯罪攻擊的例行確認。

返回的ID表示目標選擇，而不是攻擊成功。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

費用取決於裝載候選人的數量、他們的物品和規則。沒有新的線程等待或網路輪詢設備。


## 範例

### 五個單元格中最近的 Enemy：簡寫形式

```vb
SUB Main()
    # 5 = Enemy × notoriety；第二個5 =半徑，這些是不同的參數。
    VAR enemy = UO.AttackNearest(5, 5)
    IF enemy = 0 THEN
        # 在這種情況下，沒有發生攻擊。
        RETURN
    END IF
    # 我們記住 ID 已為下一個腳本操作選擇的目標。
    UO.AddObject("combat_target", enemy)
END SUB
```

**參數與執行說明:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask 殘疾人， aliveOnly=false, visibleOnly=false。為了確保排除死者，請使用下面的完整表格。

### 僅給定身體和相同高度：所有沒有類別的標誌

```vb
SUB Main()
    # 每個變數對應下面的一個呼叫位置。
    VAR status = "5|6"          # Enemy 或 Murderer，不是 5th/6th 專案。
    VAR radius = 8              # 半徑 8 單元格，無延遲。
    VAR bodies = "0x0190|0x0191" # 只有這兩個body；不是裝甲型。
    VAR heightTolerance = 0     # 目標的 Z 必須與玩家的 Z 相符。
    VAR chooseNearest = true    # 最接近的過濾。
    VAR bodyHue = -1            # Hue 機構不限； 0 意味著 hue 0。
    VAR equipmentClasses = -1   # 沒有服裝/職業優先過濾器。
    VAR requireAlive = true
    VAR requireVisible = true
    VAR enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_same_height", enemy)
    END IF
END SUB
```

**參數與執行說明:**

- maxZ=0 對於嚴格的高度比較很有用，但可能會切斷步驟上的目標。 visibleOnly 不檢查牆壁。所有九個參數均已簽署；返回 ID，而不是 true。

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

### nearest=false：清單中的第一個，不是最遠的一個

```vb
SUB Main()
    # 無需按距離排序；我們要求Enemy，活生生的、可見的。
    VAR sortByDistance = false
    VAR target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true)
    IF target = 0 THEN
        RETURN
    END IF
    UO.AddObject("current_enemy", target)
END SUB
```

**參數與執行說明:**

- 10 - 半徑，4 - 允許差異Z，標誌停用color和classMask後的-1。在世界更新之間，不保證客戶端清單的順序。對於可預測的接近度，請使用 true。

### 重新排序自訂群組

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

    # 同樣的衣服，但現在獵人比DTMH更重要。
    VAR priority = "охотник|DTMH|тяжёлый"
    VAR enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("priority_enemy", enemy)
    END IF
END SUB
```

**參數與執行說明:**

- 僅標籤的順序變更：無需在客戶端新增新的服裝表或名稱。若要防止 fallback 過重，請將其從 priority 中刪除。

---

[ru](API-UO-AttackNearest) · [en](API-UO-AttackNearest-en) · [uk](API-UO-AttackNearest-uk) · [de](API-UO-AttackNearest-de) · [fr](API-UO-AttackNearest-fr) · [it](API-UO-AttackNearest-it) · [es](API-UO-AttackNearest-es) · [zh-tw](API-UO-AttackNearest-zh-tw) · [ja](API-UO-AttackNearest-ja) · [ko](API-UO-AttackNearest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
