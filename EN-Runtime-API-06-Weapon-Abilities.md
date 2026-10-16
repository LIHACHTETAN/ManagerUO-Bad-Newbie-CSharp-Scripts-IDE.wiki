[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Runtime API - Weapon Abilities

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](EN-UO-Topic-combat#uo-getabilityid)

[Combat](EN-UO-Topic-combat)

Resolves a weapon ability name or number string in the ID client directory.


<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](EN-UO-Topic-combat#uo-getabilityname)

[Combat](EN-UO-Topic-combat)

Returns the name of a weapon's ability from its ID directory.


<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](EN-UO-Topic-combat#uo-getactiveability)

[Combat](EN-UO-Topic-combat)

Reads the name of your character's activated combat ability.


<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](EN-UO-Topic-combat#uo-getweaponabilities)

[Combat](EN-UO-Topic-combat)

Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.


<a id="api-uo-useability"></a>
### [UO.UseAbility](EN-UO-Topic-combat#uo-useability)

[Combat](EN-UO-Topic-combat)

Requests the ability available to the current weapon.


<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](EN-UO-Topic-combat#uo-useprimaryability)

[Combat](EN-UO-Topic-combat)

Summons the weapon's primary ability.


<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](EN-UO-Topic-combat#uo-usesecondaryability)

[Combat](EN-UO-Topic-combat)

Summons an additional weapon ability.
