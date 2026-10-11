[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# 運行時 API - 武器能力

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](ZH-TW-UO-Topic-combat#uo-getabilityid)

[戰鬥](ZH-TW-UO-Topic-combat)

透過客戶端能力目錄將武器能力的名稱解析為其數字ID。對於逆轉換，使用GetAbilityName。

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](ZH-TW-UO-Topic-combat#uo-getabilityname)

[戰鬥](ZH-TW-UO-Topic-combat)

返回ID處的武器能力名稱，以1開頭。未知 ID 傳回空字串。

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](ZH-TW-UO-Topic-combat#uo-getactiveability)

[戰鬥](ZH-TW-UO-Topic-combat)

以字串形式傳回角色目前活躍戰鬥能力的名稱。

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](ZH-TW-UO-Topic-combat#uo-getweaponabilities)

[戰鬥](ZH-TW-UO-Topic-combat)

傳回目前角色的正ID武器能力陣列。 ID 中移除主動能力標誌。如果沒有角色/能力，則數組為空。

<a id="api-uo-useability"></a>
### [UO.UseAbility](ZH-TW-UO-Topic-combat#uo-useability)

[戰鬥](ZH-TW-UO-Topic-combat)

通过名称或数字ID激活武器能力。 CastAbility 是UseAbility 的別名。如果 ID 无效/无字符，则返回 0；接受请求并不能保证成功命中服务器。

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](ZH-TW-UO-Topic-combat#uo-useprimaryability)

[戰鬥](ZH-TW-UO-Topic-combat)

啟動目前裝備工具的主要武器能力。

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](ZH-TW-UO-Topic-combat#uo-usesecondaryability)

[戰鬥](ZH-TW-UO-Topic-combat)

啟動目前裝備工具的副武器能力。
