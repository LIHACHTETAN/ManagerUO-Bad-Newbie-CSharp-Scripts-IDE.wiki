# UO.FindMan

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 notoriety、距離、高度、身體和 hue 找出一個 serial。用於預先選擇目標而不自動攻擊。

## 完整語法

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

## 參數

- `notoriety` — 從伺服器收到的角色態度狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable。數字表示一種狀態； "5|6" 或數字數組 - 以上任何一種。這不是衣服的顏色或班級的顏色。負數（通常 -1), 0xFFFF, "any"、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇 Enemy，並且不會自動任何 NPC/怪物;實際值取決於伺服器。
- `distance` — 單元格中的水平半徑包括：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用 UO.FindDistance() 而不是無限搜尋。 0 離開相同的單元 X/Y。不是路線的長度；此參數不檢查障礙物和地板。
- `nearest` — 預設true/1－最近的，如果距離相等，則serial較小；false/0 是客戶列表中的第一個，而不是最遠的。
- `maxZ` — 最大限度 abs(Z 目標- Z 你的角色）包含在內，以單位為單位 Z 和平。這不是樓層或牢房的數量 X/Y. maxZ=4 在 Z 玩家 10 承認 Z 目標 6..14; 0 要求高度完全相同。預設/對於負數，它被採用 UO.FindVertical()。樓梯上平等 Z 可能會排除所需的目標。即使是很小的差異 Z 並不能證明該樓層的可用性。
- `body` — Graphic角色的身體/NPC，而不是特定角色的ID，也不是所穿盔甲的type。數字、hex 字串、"0x0190|0x0191" 字串或數字陣列。 0x0190 (400) - 人類男性； 0x0191 (401) - 女性人類。面具將兩個身體結合在一起。此清單不會自動包含其他種族、幽靈或變形；【標準機構表】(human.md)。負數（預設為 -1）、0xFFFF、"any"、空字串或空數組 - 任何主體。沒有有效數字的未知文字會產生空結果。
- `color` — mobile本身的Hue：Integer或數字/hex字串。負數（預設為 -1）和 0xFFFF - 任何 hue； 0 正是 hue 0，而不是任何值。不是 notoriety 條帶的顏色或衣服的顏色。此參數不檢查所配戴物品的顏色。
- `includeSelf` — 如果滿足其他過濾條件，true/1 允許 self；false/0 預設排除。 Ignore 也適用於 self。

## 傳回值

Integer serial 或 0 無結果。看看id <> 0；這不是 Boolean 也不是數量。不改變FindItem/FindCount/GetFoundItems且不發動攻擊。

## 行為

- 本機搜尋：僅已下載的mobiles。考慮Ignore；self 被排除在外，支援它的命令中明確的 includeSelf=true 除外。容器和物品不是mobiles。
- 條件一起適用 (AND)。 body/notoriety 內的有效替代方案透過 OR 進行組合。搜尋不會更改 FindItem、FindCount 和 GetFoundItems。
- 在 body/notoriety 中，具有有效數字的遮罩恰好使用這些："any|5" 仍然將其限制為值 5。有效數字旁邊的空白/無效元素將被忽略。無限制，單獨轉讓-1。不要將此規則延續到 classMask：未知的類別名稱會拒絕整個清單。
- 團隊不會打開世界區域，不會跑向目標，也不檢查路線的通行性。在選擇和伺服器處理之間，世界的狀態可能會發生變化。
- true和1的傳輸對於標誌來說是等效的，false和0也是如此。其他非零數也轉換為true，但8/9不是單獨的模式；使用透明true/false。
- 確切順序：notoriety、distance、nearest、maxZ、body、color、includeSelf。與AttackNearest和GetMobiles不同。
- 沒有 classMask、aliveOnly 或 visibleOnly 參數。必要時，單獨檢查找到的ID；要在所有活的/可見的中進行選擇，請使用 GetMobiles，以便最近的死者不會遮蓋其餘的。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. CompactFindMan

解析 1..7 參數。

透過 FilterMobiles 應用通用過濾器。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindMan`.

#### 2. FilterMobiles

返回匹配的 mobiles。

當nearest=true時則按距離和serial排序； FirstOrDefault 返回 ID/0。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

搜尋不會產生攻擊的副作用。


## 範例

### 找到並保存最近的盟友

```vb
SUB Main()
    # 搜尋不會攻擊任何內容：我們保存結果以供下一步操作。
    VAR ally = UO.FindMan(2, 12)
    IF ally = 0 THEN
        RETURN
    END IF
    UO.AddObject("ally_nearby", ally)
END SUB
```

**參數與執行說明:**

- 2 - Ally、12 - 半徑。其餘：nearest=true、maxZ=FindVertical()，任何body/hue、self除外。隊伍只拯救目標，不攻擊。

### 在繼續下一步之前指定每個條件

```vb
SUB Main()
    # 這裡 nearest 排在第三：順序與 AttackNearest 不同。
    VAR status = 5
    VAR radius = 8
    VAR nearest = true
    VAR height = 4
    VAR bodies = "0x0190|0x0191"
    VAR bodyHue = -1
    VAR includeMe = false
    VAR enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe)
    IF enemy <> 0 THEN
        IF UO.IsDead(enemy) = 0 THEN
            UO.Attack(enemy)
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- IsDead 單獨檢查。 body 指定機構；bodyHue=-1不限於hue。該團隊不按服裝分類。

### 尋找第一個具有特定 hue 的 mobile

```vb
SUB Main()
    VAR chosenHue = 0x0455 # 範例 hue 主體；替換為所需的值。
    VAR mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false)
    IF mobile = 0 THEN
        RETURN
    END IF
    # 我們保存它以供檢查/進一步的腳本，沒有攻擊。
    UO.AddObject("body_hue_match", mobile)
END SUB
```

**參數與執行說明:**

- 第一個 -1 停用 notoriety，第二個 -1 停用 body。第三位的false關閉排序；最後一個false不包含self。 Hue 衣服不託運。

---

[ru](API-UO-FindMan) · [en](API-UO-FindMan-en) · [uk](API-UO-FindMan-uk) · [de](API-UO-FindMan-de) · [fr](API-UO-FindMan-fr) · [it](API-UO-FindMan-it) · [es](API-UO-FindMan-es) · [zh-tw](API-UO-FindMan-zh-tw) · [ja](API-UO-FindMan-ja) · [ko](API-UO-FindMan-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
