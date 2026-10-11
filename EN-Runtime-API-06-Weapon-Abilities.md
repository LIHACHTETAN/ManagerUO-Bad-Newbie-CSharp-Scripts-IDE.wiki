[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Runtime API - Weapon Abilities

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](EN-UO-Topic-combat#uo-getabilityid)

[Combat](EN-UO-Topic-combat)

Resolves the name of a weapon's ability to its numeric ID via the client ability catalog. For the inverse conversion, use GetAbilityName.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](EN-UO-Topic-combat#uo-getabilityname)

[Combat](EN-UO-Topic-combat)

Returns the name of the weapon's ability at ID, starting with 1. Unknown ID returns the empty string.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](EN-UO-Topic-combat#uo-getactiveability)

[Combat](EN-UO-Topic-combat)

Returns the name of the character's currently active combat ability as a string.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](EN-UO-Topic-combat#uo-getweaponabilities)

[Combat](EN-UO-Topic-combat)

Returns an array of positive ID weapon abilities of the current character. The active ability flag is removed from ID. If there is no character/abilities, the array is empty.

<a id="api-uo-useability"></a>
### [UO.UseAbility](EN-UO-Topic-combat#uo-useability)

[Combat](EN-UO-Topic-combat)

Activates a weapon ability by its name or numeric ID. CastAbility is an alias of UseAbility. Returns 0 if ID is invalid/no character; Accepting a request does not guarantee a successful hit on the server.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](EN-UO-Topic-combat#uo-useprimaryability)

[Combat](EN-UO-Topic-combat)

Activates the primary weapon ability of the currently equipped weapon.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](EN-UO-Topic-combat#uo-usesecondaryability)

[Combat](EN-UO-Topic-combat)

Activates the secondary weapon ability of the currently equipped weapon.
