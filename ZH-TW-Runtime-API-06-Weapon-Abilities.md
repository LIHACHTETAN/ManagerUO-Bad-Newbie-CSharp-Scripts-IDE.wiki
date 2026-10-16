[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# 運行時 API - 武器能力

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](ZH-TW-UO-Topic-combat#uo-getabilityid)

[戰鬥](ZH-TW-UO-Topic-combat)

解析ID客戶端目錄中的武器能力名稱或數字字串。


<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](ZH-TW-UO-Topic-combat#uo-getabilityname)

[戰鬥](ZH-TW-UO-Topic-combat)

從 ID 目錄中返回武器能力的名稱。


<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](ZH-TW-UO-Topic-combat#uo-getactiveability)

[戰鬥](ZH-TW-UO-Topic-combat)

讀取你的角色所啟動的戰鬥能力的名稱。


<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](ZH-TW-UO-Topic-combat#uo-getweaponabilities)

[戰鬥](ZH-TW-UO-Topic-combat)

Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。


<a id="api-uo-useability"></a>
### [UO.UseAbility](ZH-TW-UO-Topic-combat#uo-useability)

[戰鬥](ZH-TW-UO-Topic-combat)

請求當前武器可用的能力。


<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](ZH-TW-UO-Topic-combat#uo-useprimaryability)

[戰鬥](ZH-TW-UO-Topic-combat)

召喚武器的主要能力。


<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](ZH-TW-UO-Topic-combat#uo-usesecondaryability)

[戰鬥](ZH-TW-UO-Topic-combat)

召喚額外的武器能力。
