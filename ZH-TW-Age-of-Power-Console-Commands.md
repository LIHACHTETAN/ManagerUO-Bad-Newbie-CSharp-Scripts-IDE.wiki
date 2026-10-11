[Українська](Age-of-Power-Console-Commands) · [Русский](RU-Age-of-Power-Console-Commands) · [English](EN-Age-of-Power-Console-Commands) · [Deutsch](DE-Age-of-Power-Console-Commands) · [Français](FR-Age-of-Power-Console-Commands) · [Italiano](IT-Age-of-Power-Console-Commands) · [Español](ES-Age-of-Power-Console-Commands) · [繁體中文](ZH-TW-Age-of-Power-Console-Commands) · [日本語](JA-Age-of-Power-Console-Commands) · [한국어](KO-Age-of-Power-Console-Commands)

# Age of Power - 玩家控制台指令

[Age of Power](ZH-TW-Age-of-Power) · [來源](ZH-TW-Age-of-Power-Sources)

[這些命令是什麼？](#這些命令是什麼) · [基本指令](#基本指令) · [招商](#招商) · [通用命令](#通用命令) · [溝通](#溝通) · [工藝](#工藝) · [性格和技能](#性格和技能) · [監獄和統計數據](#監獄和統計數據) · [動物管理](#動物管理) · [居家管理](#居家管理) · [船舶管制](#船舶管制) · [銀行帳戶](#銀行帳戶) · [公會](#公會) · [其他字元命令](#其他字元命令)


> 此列表針對複製進行了標準化，並不描述伺服器的內部實作。

## 這些命令是什麼？

指令Age of Power是角色在遊戲中所說的片語。 ClassicUO 將它們作為常規語音資料包發送到伺服器，伺服器決定該線路是命令還是常規語音。它們不包含在 Runtime API C# Scripts IDE 中，也不應添加到 [Runtime API 手冊](ZH-TW-Runtime-API-Manual) 中。

在原始清單中，使用印刷字元`‘`作為前綴。對於複製，此處使用常用的ASCII-撇號`'`。

### 手動輸入

打開遊戲輸入行，寫下整個指令並按`Enter`：

```text
'pc status
```


使用 `UO.Say` 確保線路以語音傳送至伺服器：




## 基本指令

|命令/短語 |目的地 |
| --- | --- |
| `bank` |他在銀行家附近打開了一個私人銀行保險箱。 |
| `guards` |在城市警戒區呼叫警衛防範兇手和罪犯。 |

## 招商

將`<имя>`替換為NPC商戶的確切名稱。

| 命令/短語 | 目的和條件 |
| --- | --- |
| `<имя> buy` |開啟附近的NPC產品清單。 |
| `<имя> sell` |显示 backpack 中 NPC 准备购买的商品。 |
| `<имя> balance` |了解您自己的商家的財務狀況。 |
| `<имя> gold` |從您自己的商人處取得所賺取的黃金。 |
| `<имя> deed` |刪除自己的商家；要求40000黃金在銀行帳戶中指定，未售出的物品移至銀行。 |
| `'pc allprice` |為包包中的所有物品設定價格。 |

## 通用命令

|團隊|目的地 |
| --- | --- |
| `'time` |顯示目前時間。 |
| `'name` |顯示名稱。 |
| `'where` |顯示角色目前的座標。 |
| `'changepack` | 改變主要 backpack;新的 backpack 必須在當前的一個中。 |
| `'rstats <radius>` |顯示給定半徑內事物的數量。 |
| `'allnames` |該指令出現在清單中，但其中未指示其描述。 |
| `'resend` |刷新螢幕；在幫助中建議針對紋理顯示錯誤。 |

## 溝通

|命令/前綴 |目的地 |
| --- | --- |
| `! <текст>` |吶喊：尖叫。範圍 - `SumStat / 10` 步。 |
| `; <текст>` |竊竊私語：竊竊私語。範圍 - 幾個步驟或`SumStat / 100`。 |
| `'asay <текст>` |致聯盟公會所有成員的訊息。 |
| `'gsay <текст>` |向線上公會成員發送訊息。 |
| `'rsay <текст>` |給自己種族成員的訊息；列出了哈比人、精靈、矮人、卓爾精靈、吸血鬼和獸人。 |

## 工藝

|團隊|目的地 |
| --- | --- |
| `'pc craft <число>` |嘗試成功後，重複生產所選項目指定的次數。 |
| `'craftcreate 0` |摧毀創造的事物；描述將其定義為訓練時的資源節省模式。 |
| `'craftcreate 1` |再次離開創造的事物。 |
| `'pc craft pack` |選擇一個套件來儲存已建立的項目。限制 - 每件行李241 件。 |

## 性格和技能

|團隊|目的地 |
| --- | --- |
| `'pc heal self` |用繃帶治療自己。 |
| `'pc heal lt` |用最后的目标绷带进行治疗。 |
| `'pc quaf <тип>` | 喝指定類型的藥水。可用類型： `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana`, `lsd`。該命令的輸入完全如下 `quaf`，以及毒藥的類型 - 作為 `posion`. |
| `'pc follow start` |選擇一個要遵循的目標；重複的通話停止如下。 |
| `'pc recharge on` / `'pc recharge off` |啟用或停用馬克的符文充能模式。指示的機會是30%。 |
| `'pc repeat on` / `'pc repeat off` |啟用或停用自動重複資源擷取。 |
| `'pc autoarm on` / `'pc autoarm off` |在`pc heal`和`pc quaf`之後啟用或停用武器的自動裝備。 |
| `'pc mine <направление>` |在相對於角色的選定方向開採礦石。列表寫為`center\|n\|s\|e\|w\|ne\|se\|sw\|ne`；保留重複`ne`，因為未指定選項`nw`。 |
| `'pc <skill>` |使用技能的全名或下表中指定的縮寫。 |

### 技能名稱和縮寫

|技能|有效選項 |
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
|物品辨識| `ITEMID`、`II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
|口味識別| `TASTEID`、`TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## 監獄和統計數據

|命令/短語 |目的地 |
| --- | --- |
| `jail time left` |在監獄中時，以秒為單位顯示剩餘時間。 |
| `i want to be weakened` |在藍色人形 NPC 附近將 Strength 減少 1。 **重要：**頁面列印選項`weaked`，並在描述中-`weakened`；應在遊戲中檢查伺服器接受的確切版本。 |
| `i want to be slower` |将 Dexterity 在适当的 NPC 附近减一。 |
| `i want to be stupid` |将 Intelligence 在适当的 NPC 附近减一。 |
| `i want to lock my <str\|dex\|int>` |阻止所選統計資料的成長。 |
| `i want to unlock my <str\|dex\|int>` |解鎖所選統計資料的成長。 |

伺服器可能會延遲多次重試降級命令。不要盲目重複：有警告稱，重複五次可以使統計數據減少五個單位。

## 動物管理

將 `<имя>` 替換為您寵物的名字。

|短語 |目的地 |
| --- | --- |
| `<имя> come` |打電話給你的寵物。 |
| `<имя> kill` |指令對選定目標進行攻擊。 |
| `<имя> follow` |命令跟隨主人。 |
| `<имя> stop` |阻止寵物。 |
| `<имя> release` |釋放寵物。 |
| `<имя> transfer` |透過目標將您的寵物轉移給另一個主人。 |

## 居家管理

在家中說出短語，然後從出現的目標中選擇所需的物件。

|短語 |目的地 |
| --- | --- |
| `I wish to lock this down` |確保房屋內的物品安全。 |
| `I wish to secure this` |使容器只有所有者和朋友才能訪問。 |
| `I wish to release this` |取消固定或固定。 |
| `I wish to remove this` |根據伺服器規則刪除房屋中選定的物品。 |

## 船舶管制

|短語 |目的地 |
| --- | --- |
| `Forward` |開始前進。 |
| `Backward` |开始向后移动。 |
| `Turn left` |左轉。 |
| `Turn right` |右转。 |
| `Turn around` |轉動180度。 |
| `One left` |向左移動一個單元格。 |
| `One right` |向右移動一個單元格。 |
| `Drop anchor` |拋錨並停止。 |
| `Raise anchor` |起錨。 |
| `Convert to deed` |推動船舶行動。 |

## 銀行帳戶

這些團隊在銀行家附近工作。

|團隊|目的和條件|
| --- | --- |
| `'bank add` |選擇黃金並將其存入您的銀行帳戶；所示費用為1%。 |
| `'bank withdraw` |從帳戶提取黃金；所示費用為4%。 |
| `'bank balance` |显示账户余额。 |
| `'bank bill <число>` |建立指定金額的支票；顯示的價格是250黃金。 |

## 公會

團隊在公會石附近工作。

|團隊|目的和條件|
| --- | --- |
| `'guild cloak 1` |購買普通的公會斗篷；顯示的價格是 1 000 黃金，50% - 到國庫。 |
| `'guild cloak 2` |購買`+5`物理防禦和`+5`全魔抗的斗篷；顯示的價格是10000黃金，50%-到國庫。 |
| `'guild cloak 3` |與選項2具有相同的屬性與價格。 |
| `'guild cloak 4` |購買`+9`物理防禦和`+9`全魔抗的斗篷；顯示的價格是100000黃金，50%-到國庫。 |
| `'guild cloak 5` |與選項2具有相同的屬性與價格。 |
| `'guild pay` |缴纳行会税。 |
| `'guild pay 0` |還清所有債務。 |
| `'guild pay <число>` |支付指定金額。 |
| `'guild balance` |顯示公會金庫的狀況。 |

### 只限公會長使用

|團隊|目的和條件|
| --- | --- |
| `'guild tax` |取消所有參與者的既定稅金。 |
| `'guild tax <число>` |為所有參與者設定稅金。 |
| `'guild tax <число> <serial>` |為特定角色設定稅金。 |
| `'guild showtax` |顯示債務表。 |
| `'guild withdraw <число>` |透過支票從國庫提領資金。最低 - 1 000 金幣；支票的成本是250金。 |

## 其他字元命令

|團隊|目的地 |
| --- | --- |
| `'pc status` |展現業力、名譽、殺戮、飽足感和魔法抗性。 |
| `'pc net` |開啟一組用於顯示伺服器訊息和物件的設定。 |
| `'pc net all on` / `'pc net all off` |啟用或停用所有系統訊息。 |
| `'pc norrobe on` / `'pc norrobe off` |在復活長袍中啟用或停用復活。拼字`norrobe`保留且未更正。 |
| `'pc lock <пароль>` |阻止角色訪問銀行。密碼無法在 Wiki/腳本中發布或儲存。 |
| `'pc unlock <пароль>` |解鎖對銀行的訪問。密碼無法在 Wiki/腳本中發布或儲存。 |

另請參閱：[Age of Power](ZH-TW-Age-of-Power)、[任務](ZH-TW-Age-of-Power-Quests)、[製作和資源](ZH-TW-Age-of-Power-Crafting)、[安全與規則](ZH-TW-Security-and-Server-Rules)。

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [API](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes)
