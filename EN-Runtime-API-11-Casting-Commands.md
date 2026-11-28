[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API — Cast commands

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-cast"></a>
### [UO.Cast](EN-UO-Topic-magic#uo-cast)

[Magic](EN-UO-Topic-magic)

Requests the use of a spell by name. Exactly one parameter: spellName, for example UO.Cast("Heal"). The target is selected separately: with the mouse using the appeared crosshair or via WaitTargetObject before Cast. Accepting a request does not confirm a successful effect.


<a id="api-uo-castability"></a>
### [UO.CastAbility](EN-UO-Topic-magic#uo-castability)

[Magic](EN-UO-Topic-magic)

Toggles the currently selected ability of the current weapon via UseAbility: Calling an already selected ability again deselects it.


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](EN-UO-Topic-magic#uo-casttoobject)

[Magic](EN-UO-Topic-magic)

Places a waiting object target and sends a spell by name or numeric ID.


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](EN-UO-Topic-magic#uo-isactivespellability)

[Magic](EN-UO-Topic-magic)

Checks whether the server has reported the active state of the selected ability/spell. Useful before reactivating a channeled ability. It does not turn on anything, does not cast or select a target.


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](EN-UO-Topic-magic#uo-ticksspell)

[Magic](EN-UO-Topic-magic)

Reads the saved mark TicksSpell.
