[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API - Combat and abilities

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-attack"></a>
### [UO.Attack](EN-UO-Topic-combat#uo-attack)

[Combat](EN-UO-Topic-combat)

Attacks a mobile phone with the specified ObjID.

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](EN-UO-Topic-combat#uo-attacknearest)

[Combat](EN-UO-Topic-combat)

Selects a character by notoriety and additional filters distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly, then sends an attack request. classMask selects custom rules for equipped equipment and their priority; rules are created via UO.SetClassMask. The returned non-zero value is the selected serial; 0 - no suitable target. Supports 1–9 arguments.

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](EN-UO-Topic-combat#uo-iswarmode)

[Combat](EN-UO-Topic-combat)

true, if the selected character or creature is in combat mode; otherwise false.

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](EN-UO-Topic-combat#uo-lastattack)

[Combat](EN-UO-Topic-combat)

Returns the serial number (ID) of the last mobile that the character attacked.

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](EN-UO-Topic-combat#uo-setwarmode)

[Combat](EN-UO-Topic-combat)

Enables or disables the character's war mode (combat stance).

<a id="api-uo-warmode"></a>
### [UO.WarMode](EN-UO-Topic-combat#uo-warmode)

[Combat](EN-UO-Topic-combat)

Turns on 1, turns off 0, or toggles flip combat mode.

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](EN-UO-Topic-combat#uo-wartargetid)

[Combat](EN-UO-Topic-combat)

Returns serial (ID) of the current combat target (the mobile that is currently being attacked).
