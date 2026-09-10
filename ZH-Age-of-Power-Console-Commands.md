# Age of Power — 玩家主控台指令

<!-- LOCALIZED-NAVIGATION:START -->
**導覽:**
- [指南](Manual-ZH)
- [安裝](ZH-Installation)
- [Bad Newbie](ZH-Bad-Newbie)
- [Basic Runtime 與 IDE](ZH-Basic)
- [AutoLoad 與巨集](ZH-AutoLoad)
- [API Manual](ZH-API-Manual)
- [完整 Runtime API](Runtime-API-Manual)
- [建置與測試](ZH-Build-and-Testing)
- [疑難排解](ZH-Troubleshooting)
- [語言](Languages)

**Age of Power:**
- [概覽](ZH-Age-of-Power)
- [伺服器指令](ZH-Age-of-Power-Console-Commands)
- [任務](ZH-Age-of-Power-Quests)
- [製作](ZH-Age-of-Power-Crafting)
- [資源](ZH-Age-of-Power-Resources)
- [物品目錄](ZH-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## 這些指令的用途

Age of Power 指令是角色在遊戲中說出的語句。ClassicUO 會將其當作一般語音封包傳送至伺服器，由伺服器判斷字串是指令還是普通對話。這些指令不屬於 Basic IDE Runtime API，請勿加入 [Basic API 手冊](EU-API-Manual)。

請使用一般 ASCII 撇號 `'` 作為指令前綴，以便安全複製指令。

### 手動輸入

開啟遊戲內輸入列，輸入完整指令，然後按下 `Enter`：

```text
'pc status
```

### 從 Basic 指令碼呼叫指令

使用 `UO.Say`，讓字串以語音形式傳送至伺服器：

```basic
SUB Main()
    UO.Say("'pc status")
END SUB
```

請勿使用本機 `UO.Exec(...)` 呼叫伺服器指令；此呼叫用於 Basic Runtime 指令。

## 主要指令

| 指令或語句 | 用途 |
| --- | --- |
| `bank` | 在 banker 附近使用時，開啟角色的個人銀行箱。 |
| `guards` | 位於城市 Guard Zone 時，呼叫 guard 對付 Murderer 或 Criminal。 |

## 商人

將 `<name>` 替換為 NPC vendor 的確切名稱。

| 指令或語句 | 用途與條件 |
| --- | --- |
| `<name> buy` | 開啟附近 NPC 的商品清單。 |
| `<name> sell` | 顯示 NPC 願意購買的背包物品。 |
| `<name> balance` | 顯示自有 vendor 的款項餘額。 |
| `<name> gold` | 從自有 vendor 收取賺得的 gold。 |
| `<name> deed` | 移除自有 vendor；銀行帳戶中必須有 40 000 gold，未售出的物品會移至銀行。 |
| `'pc allprice` | 為袋中所有商品設定價格。 |

## 一般指令

| 指令 | 用途 |
| --- | --- |
| `'time` | 顯示目前時間。 |
| `'name` | 顯示名稱。 |
| `'where` | 顯示角色目前的座標。 |
| `'changepack` | 變更主要 backpack；新的 backpack 必須位於目前的 backpack 內。 |
| `'rstats <radius>` | 顯示指定半徑內的物品數量。 |
| `'allnames` | 未提供說明。 |
| `'resend` | 重新整理畫面；材質顯示異常時建議使用。 |

## 通訊

| 指令或前綴 | 用途 |
| --- | --- |
| `! <text>` | 大喊。範圍：`SumStat / 10` 步。 |
| `; <text>` | 低語。範圍：數步或 `SumStat / 100`。 |
| `'asay <text>` | 向所有同盟 guild 成員傳送訊息。 |
| `'gsay <text>` | 向你的 guild 線上成員傳送訊息。 |
| `'rsay <text>` | 向同種族成員傳送訊息：hobbits、elves、dwarves、drow、vampires 與 orcs。 |

## 製作

| 指令 | 用途 |
| --- | --- |
| `'pc craft <number>` | 成功一次後，依指定次數重複製作所選物品。 |
| `'craftcreate 0` | 銷毀製成的物品，作為節省資源的訓練模式。 |
| `'craftcreate 1` | 恢復保留製成的物品。 |
| `'pc craft pack` | 選擇存放製成物品的袋子。限制：每個袋子 241 件物品。 |

## 角色與技能

| 指令 | 用途 |
| --- | --- |
| `'pc heal self` | 對自己使用 bandages。 |
| `'pc heal lt` | 對上一個目標使用 bandages。 |
| `'pc quaf <type>` | 飲用指定類型的 potion：`agile`、`cure`、`expl`、`heal`、`ns`、`posion`、`refresh`、`str`、`mana` 或 `lsd`。可使用的拼法包括 `quaf` 與 `posion`。 |
| `'pc follow start` | 選擇要跟隨的目標；再次呼叫即可停止跟隨。 |
| `'pc recharge on` / `'pc recharge off` | 啟用或停用 Mark 時的 rune 充能。機率：30%。 |
| `'pc repeat on` / `'pc repeat off` | 啟用或停用自動重複採集資源。 |
| `'pc autoarm on` / `'pc autoarm off` | 啟用或停用在 `pc heal` 與 `pc quaf` 後自動重新裝備武器。 |
| `'pc mine <direction>` | 相對角色朝所選方向採礦：`center\|n\|s\|e\|w\|ne\|se\|sw\|ne`。 |
| `'pc <skill>` | 使用技能的完整名稱或下表中的縮寫。 |

### 技能名稱與縮寫

| 技能 | 可用形式 |
| --- | --- |
| Anatomy | `ANATOMY`, `ANAT` |
| Animal Lore | `ANIMALLORE`, `ANLORE`, `ANL` |
| Animal Taming | `TAMING`, `TAME` |
| Arms Lore | `ARMSLORE`, `ARLORE`, `ARL` |
| Begging | `BEGGING`, `BEG` |
| Blacksmithing | `BLACKSMITHING`, `BLACKSMITH`, `BS` |
| Cartography | `CARTOGRAPHY`, `CT`, `CART` |
| Detecting Hidden | `DETECTINGHIDDEN`, `DETECTH`, `DH` |
| Enticement | `ENTICEMENT`, `ENT` |
| Evaluating Intelligence | `EVALUATINGINTEL`, `EVALINT`, `EI` |
| Forensic Evaluation | `FORENSICS`, `FR` |
| Hiding | `HIDING`, `HIDE` |
| Inscription | `INSCRIPTION`, `INSCRIPT`, `INSCR` |
| Item Identification | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Taste Identification | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## 監獄與屬性

| 指令或語句 | 用途 |
| --- | --- |
| `jail time left` | 角色入獄時，以秒顯示剩餘刑期。 |
| `i want to be weakened` | 在藍色 humanoid NPC 附近將 Strength 降低一點。 |
| `i want to be slower` | 在相應 NPC 附近將 Dexterity 降低一點。 |
| `i want to be stupid` | 在相應 NPC 附近將 Intelligence 降低一點。 |
| `i want to lock my <str\|dex\|int>` | 鎖定所選屬性的成長。 |
| `i want to unlock my <str\|dex\|int>` | 解除所選屬性的成長鎖定。 |

伺服器可能延遲處理多次重複的屬性降低指令。請勿盲目重複：重複五次可能使屬性降低五點。

## 寵物控制

將 `<name>` 替換為寵物名稱。

| 語句 | 用途 |
| --- | --- |
| `<name> come` | 召喚寵物到身邊。 |
| `<name> kill` | 命令寵物攻擊所選目標。 |
| `<name> follow` | 命令寵物跟隨主人。 |
| `<name> stop` | 讓寵物停下。 |
| `<name> release` | 釋放寵物。 |
| `<name> transfer` | 透過目標游標將寵物轉交給另一位主人。 |

## 房屋控制

在屋內說出這些語句，並使用出現的目標游標選擇所需物件。

| 語句 | 用途 |
| --- | --- |
| `I wish to lock this down` | 將物品固定在屋內。 |
| `I wish to secure this` | 讓容器僅限屋主與朋友存取。 |
| `I wish to release this` | 解除固定或受保護的物品。 |
| `I wish to remove this` | 依伺服器規則移除所選房屋物品。 |

## 船隻控制

| 語句 | 用途 |
| --- | --- |
| `Forward` | 開始前進。 |
| `Backward` | 開始後退。 |
| `Turn left` | 向左轉。 |
| `Turn right` | 向右轉。 |
| `Turn around` | 使船隻旋轉 180 度。 |
| `One left` | 向左移動一格。 |
| `One right` | 向右移動一格。 |
| `Drop anchor` | 放下船錨並停止船隻。 |
| `Raise anchor` | 升起船錨。 |
| `Convert to deed` | 將船隻轉回 deed。 |

## 銀行帳戶

這些指令可在 banker 附近使用。

| 指令 | 用途與條件 |
| --- | --- |
| `'bank add` | 選擇 gold 並存入銀行帳戶；手續費為 1%。 |
| `'bank withdraw` | 從帳戶提領 gold；手續費為 4%。 |
| `'bank balance` | 顯示帳戶餘額。 |
| `'bank bill <number>` | 建立指定金額的 check；費用為 250 gold。 |

## 公會

這些指令可在 guild stone 附近使用。

| 指令 | 用途與條件 |
| --- | --- |
| `'guild cloak 1` | 購買標準 guild cloak；價格為 1 000 gold，其中 50% 存入 treasury。 |
| `'guild cloak 2` | 購買具有 `+5` 物理防禦與所有魔法抗性 `+5` 的 cloak；價格為 10 000 gold，其中 50% 存入 treasury。 |
| `'guild cloak 3` | 屬性與價格和款式 2 相同。 |
| `'guild cloak 4` | 購買具有 `+9` 物理防禦與所有魔法抗性 `+9` 的 cloak；價格為 100 000 gold，其中 50% 存入 treasury。 |
| `'guild cloak 5` | 屬性與價格和款式 2 相同。 |
| `'guild pay` | 繳納 guild tax。 |
| `'guild pay 0` | 繳清全部欠款。 |
| `'guild pay <number>` | 繳納指定金額。 |
| `'guild balance` | 顯示 guild treasury 餘額。 |

### 公會 Master only

| 指令 | 用途與條件 |
| --- | --- |
| `'guild tax` | 向所有成員收取已設定的稅款。 |
| `'guild tax <number>` | 設定所有成員的稅額。 |
| `'guild tax <number> <serial>` | 設定單一角色的稅額。 |
| `'guild showtax` | 顯示欠款表。 |
| `'guild withdraw <number>` | 以 check 從 treasury 提領金錢。最低：1 000 gold；check 費用：250 gold。 |

## 其他角色指令

| 指令 | 用途 |
| --- | --- |
| `'pc status` | 顯示 karma、fame、kills、飽食度與魔法抗性。 |
| `'pc net` | 開啟伺服器訊息與物件的顯示設定。 |
| `'pc net all on` / `'pc net all off` | 啟用或停用所有系統訊息。 |
| `'pc norrobe on` / `'pc norrobe off` | 啟用或停用穿著 resurrection robe 復活。`norrobe` 是此指令所用的拼法。 |
| `'pc lock <password>` | 鎖定角色的銀行存取權。切勿將密碼寫入 Wiki 或指令碼。 |
| `'pc unlock <password>` | 解除銀行存取鎖定。切勿將密碼寫入 Wiki 或指令碼。 |

另請參閱：[Age of Power](ZH-Age-of-Power)、[任務](ZH-Age-of-Power-Quests)、[製作與資源](ZH-Age-of-Power-Crafting)、[英文手冊](Manual-EU)。

<!-- LOCALIZED-NAVIGATION:START -->
**導覽:**
- [指南](Manual-ZH)
- [安裝](ZH-Installation)
- [Bad Newbie](ZH-Bad-Newbie)
- [Basic Runtime 與 IDE](ZH-Basic)
- [AutoLoad 與巨集](ZH-AutoLoad)
- [API Manual](ZH-API-Manual)
- [完整 Runtime API](Runtime-API-Manual)
- [建置與測試](ZH-Build-and-Testing)
- [疑難排解](ZH-Troubleshooting)
- [語言](Languages)

**Age of Power:**
- [概覽](ZH-Age-of-Power)
- [伺服器指令](ZH-Age-of-Power-Console-Commands)
- [任務](ZH-Age-of-Power-Quests)
- [製作](ZH-Age-of-Power-Crafting)
- [資源](ZH-Age-of-Power-Resources)
- [物品目錄](ZH-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
