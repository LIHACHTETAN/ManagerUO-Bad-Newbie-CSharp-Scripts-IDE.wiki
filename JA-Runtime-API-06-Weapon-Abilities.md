[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# ランタイム API - 武器の能力

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](JA-UO-Topic-combat#uo-getabilityid)

[戦闘](JA-UO-Topic-combat)

クライアントの能力カタログを介して、武器の能力の名前をその数値 ID に解決します。逆変換にはGetAbilityNameを使用します。

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](JA-UO-Topic-combat#uo-getabilityname)

[戦闘](JA-UO-Topic-combat)

1 で始まる、ID の武器の能力の名前を返します。不明な ID は空の文字列を返します。

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](JA-UO-Topic-combat#uo-getactiveability)

[戦闘](JA-UO-Topic-combat)

キャラクターの現在アクティブな戦闘能力の名前を文字列として返します。

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](JA-UO-Topic-combat#uo-getweaponabilities)

[戦闘](JA-UO-Topic-combat)

現在のキャラクターの正の ID 武器能力の配列を返します。アクティブアビリティフラグはIDから削除されます。キャラクター/アビリティがない場合、配列は空になります。

<a id="api-uo-useability"></a>
### [UO.UseAbility](JA-UO-Topic-combat#uo-useability)

[戦闘](JA-UO-Topic-combat)

名前または数値 ID によって武器の能力を有効にします。 CastAbility は UseAbility のエイリアスです。 ID が無効または文字がない場合は 0 を返します。リクエストを受け入れても、サーバーへのヒットが成功するとは限りません。

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](JA-UO-Topic-combat#uo-useprimaryability)

[戦闘](JA-UO-Topic-combat)

現在装備されている武器の主な武器能力を有効にします。

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](JA-UO-Topic-combat#uo-usesecondaryability)

[戦闘](JA-UO-Topic-combat)

現在装備している武器の二次武器能力を有効にします。
