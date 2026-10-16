[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# ランタイム API - 武器の能力

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](JA-UO-Topic-combat#uo-getabilityid)

[戦闘](JA-UO-Topic-combat)

ID クライアントディレクトリ内の武器能力名または数値文字列を解決します。


<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](JA-UO-Topic-combat#uo-getabilityname)

[戦闘](JA-UO-Topic-combat)

ID ディレクトリから武器の能力の名前を返します。


<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](JA-UO-Topic-combat#uo-getactiveability)

[戦闘](JA-UO-Topic-combat)

キャラクターの有効化された戦闘能力の名前を読み取ります。


<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](JA-UO-Topic-combat#uo-getweaponabilities)

[戦闘](JA-UO-Topic-combat)

Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) ​​を適用し、正の ID を元の順序で保存します。


<a id="api-uo-useability"></a>
### [UO.UseAbility](JA-UO-Topic-combat#uo-useability)

[戦闘](JA-UO-Topic-combat)

現在の武器で利用可能な能力をリクエストします。


<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](JA-UO-Topic-combat#uo-useprimaryability)

[戦闘](JA-UO-Topic-combat)

武器の主な能力を召喚します。


<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](JA-UO-Topic-combat#uo-usesecondaryability)

[戦闘](JA-UO-Topic-combat)

追加の武器能力を召喚します。
