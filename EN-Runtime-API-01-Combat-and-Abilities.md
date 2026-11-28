[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API - Combat and abilities

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-attack"></a>
### [UO.Attack](EN-UO-Topic-combat#uo-attack)

[Combat](EN-UO-Topic-combat)

Directs an attack request to a specific serial. Suitable when the target has already been selected by the user or found by another team; There is no independent search by clothing/distance here.


<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](EN-UO-Topic-combat#uo-attacknearest)

[Combat](EN-UO-Topic-combat)

Selects one suitable combat target and passes it to the attack handler. Filters limit acceptable characters; custom classMask sets equipment and class priority, nearest — choice within a class.


<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](EN-UO-Topic-combat#uo-iswarmode)

[Combat](EN-UO-Topic-combat)

Checks mobile's fighting stance.


<a id="api-uo-lastattack"></a>
### [UO.LastAttack](EN-UO-Topic-combat#uo-lastattack)

[Combat](EN-UO-Topic-combat)

Reads the serial of the last attack target.


<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](EN-UO-Topic-combat#uo-setwarmode)

[Combat](EN-UO-Topic-combat)

Requests the character's combat or peaceful mode.


<a id="api-uo-warmode"></a>
### [UO.WarMode](EN-UO-Topic-combat#uo-warmode)

[Combat](EN-UO-Topic-combat)

Reads or queries the character's combat mode.


<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](EN-UO-Topic-combat#uo-wartargetid)

[Combat](EN-UO-Topic-combat)

Reads the serial of the last attack target.
