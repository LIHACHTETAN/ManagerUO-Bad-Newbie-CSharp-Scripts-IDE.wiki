# UO.GetMobiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

取得符合載入字元/NPC 的 ID 陣列。當腳本需要檢查多個目標、選擇自己的目標、計算環境或在操作之前新增自己的條件時，需要使用它。

## 完整語法

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

## 參數

- `distance` — 單元格中的水平半徑包括：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用 UO.FindDistance() 而不是無限搜尋。 0 離開相同的單元 X/Y。不是路線的長度；此參數不檢查障礙物和地板。
- `notoriety` — 從伺服器收到的角色態度狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable。數字表示一種狀態； "5|6" 或數字數組 - 以上任何一種。這不是衣服的顏色或班級的顏色。負數（通常 -1), 0xFFFF, "any"、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇 Enemy，並且不會自動任何 NPC/怪物;實際值取決於伺服器。
- `body` — Graphic角色的身體/NPC，而不是特定角色的ID，也不是所穿盔甲的type。數字、hex 字串、"0x0190|0x0191" 字串或數字陣列。 0x0190 (400) - 人類男性； 0x0191 (401) - 女性人類。面具將兩個身體結合在一起。此清單不會自動包含其他種族、幽靈或變形；【標準機構表】(human.md)。負數（預設為 -1）、0xFFFF、"any"、空字串或空數組 - 任何主體。沒有有效數字的未知文字會產生空結果。
- `maxZ` — 最大限度 abs(Z 目標- Z 你的角色）包含在內，以單位為單位 Z 和平。這不是樓層或牢房的數量 X/Y. maxZ=4 在 Z 玩家 10 承認 Z 目標 6..14; 0 要求高度完全相同。預設/對於負數，它被採用 UO.FindVertical()。樓梯上平等 Z 可能會排除所需的目標。即使是很小的差異 Z 並不能證明該樓層的可用性。
- `nearest` — true/1 將陣列從最近到最遠排序，如果相等則按 serial 排序。 false/0預設保留客戶訂單。這不是附加半徑或對一個物件的選擇。
- `includeSelf` — 如果所有其他濾鏡和 Ignore 允許，true/1 允許您啟用 self。 false/0 預設不包含 self。包含並不能保證 self 的存在。
- `aliveOnly` — true/1 不包含 mobiles 和 IsDead != 0；false/0預設不加入此條件。不將HP與零進行比較，不搜索屍體物品，不保證目標被召喚後仍活著。
- `visibleOnly` — true/1依據ClassicUO目前狀態要求IsVisible=1；false/0預設不新增條件。這是載入物件對客戶端的可見性，而不是牆壁/視線檢查。對於幾何檢查，有一個帶有座標的單獨的 UO.CheckLOS；伺服器仍可能拒絕該操作。

## 傳回值

Array<Integer> - serial mobiles。空數組意味著沒有匹配項；在 targets[0] 之前檢查 GetArrayLength。不是 body/type，不是總 HP，不是 1/0。不含參數的形式仍適用 FindDistance/FindVertical/Ignore，但不包含 self。

## 行為

- 本機搜尋：僅已下載的mobiles。考慮Ignore；self 被排除在外，支援它的命令中明確的 includeSelf=true 除外。容器和物品不是mobiles。
- 條件一起適用 (AND)。 body/notoriety 內的有效替代方案透過 OR 進行組合。搜尋不會更改 FindItem、FindCount 和 GetFoundItems。
- 在 body/notoriety 中，具有有效數字的遮罩恰好使用這些："any|5" 仍然將其限制為值 5。有效數字旁邊的空白/無效元素將被忽略。無限制，單獨轉讓-1。不要將此規則延續到 classMask：未知的類別名稱會拒絕整個清單。
- 團隊不會打開世界區域，不會跑向目標，也不檢查路線的通行性。在選擇和伺服器處理之間，世界的狀態可能會發生變化。
- true和1的傳輸對於標誌來說是等效的，false和0也是如此。其他非零數也轉換為true，但8/9不是單獨的模式；使用透明true/false。
- 支援 0..8 位置參數。 classMask 和 color 不在該指令中；此處不要保留參數 AttackNearest 的順序。
- 陣列 - 快照 ID。目標稍後可能會消失；如果搜尋和操作之間存在等待，請重新檢查 Exists。沒有任何東西會自行攻擊。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. CompactGetMobiles

解析 0..8 參數；nearest 預設為 false。

透過不含參數 classMask 和 color 的過濾器。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

#### 2. FilterMobiles

迭代載入的 mobiles 並套用條件。

不建立路線或發送攻擊。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 3. CompactGetMobiles

當nearest=true時，按距離和serial排序，然後建立一個值數組Integer。

空搜尋傳回長度為 0 的陣列。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

這是本地物件列表，而不是對整個地圖人口的伺服器端請求。


## 範例

### 選擇最近的盟友並啟用以下功能

```vb
SUB Main()
    VAR radius = 12
    VAR allyStatus = 2    # Ally;由伺服器分配。
    VAR anyBody = -1
    VAR maxHeight = 8
    VAR nearestFirst = true
    VAR includeMe = false
    VAR livingOnly = true
    VAR visibleOnly = true
    VAR allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly)
    IF GetArrayLength(allies) = 0 THEN
        RETURN
    END IF
    UO.AddObject("leader", allies[0])
    # 距離 Follow=2 是與 radius=12 搜尋分開的設定。
    UO.Follow(allies[0], 2, false)
END SUB
```

**參數與執行說明:**

- nearestFirst=true 讓 allies[0] 成為最接近的盟友。 Follow 包括背景行走；UO.Follow(0) 停止。盟友的名字/職業不是由該命令決定的。

### 計算危險目標並根據其數量選擇行動

```vb
SUB Main()
    # 狀態5/6，半徑5，任意體，從Z到4的區別，無排序/self。
    VAR enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true)
    VAR count = GetArrayLength(enemies)
    IF count = 1 THEN
        UO.Attack(enemies[0])
    ELSEIF count > 1 THEN
        # 對於多個目標，此場景不會發動攻擊。
        UO.Alarm()
    END IF
END SUB
```

**參數與執行說明:**

- 這裡nearest=false是合適的：計數器很重要。 GetArrayLength 是 mobiles 的數量，而不是堆疊中的項目數量。 Alarm 向日誌列印一條通知。

### 清單位於相同的儲存格和高度（包括其本身）

```vb
SUB Main()
    # 我們限制 X/Y 和 Z，之後我們計算剩餘的字元。
    VAR sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false)
    VAR i = 0
    VAR others = 0
    WHILE i < GetArrayLength(sameCell)
        IF sameCell[i] <> UO.GetSerial("self") THEN
            others += 1
        END IF
        i += 1
    WEND
    IF others > 0 THEN
        UO.Alarm()
    END IF
END SUB
```

**參數與執行說明:**

- distance=0 - 相同的 X/Y，maxZ=0 - 相同的 Z。 body僅限於兩個graphic。 includeSelf=true 允許 self，但它仍然必須適合 body 和 aliveOnly。此範例報告同一方塊上的其他字元。

---

[ru](API-UO-GetMobiles) · [en](API-UO-GetMobiles-en) · [uk](API-UO-GetMobiles-uk) · [de](API-UO-GetMobiles-de) · [fr](API-UO-GetMobiles-fr) · [it](API-UO-GetMobiles-it) · [es](API-UO-GetMobiles-es) · [zh-tw](API-UO-GetMobiles-zh-tw) · [ja](API-UO-GetMobiles-ja) · [ko](API-UO-GetMobiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
