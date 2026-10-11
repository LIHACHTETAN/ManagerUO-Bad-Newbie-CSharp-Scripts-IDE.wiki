[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API — Cast commands

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-cast"></a>
### [UO.Cast](EN-UO-Topic-magic#uo-cast)

[Magic](EN-UO-Topic-magic)

Sends a request to use a spell/skill. The string form with one argument returns 1 if the client accepts the request and 0 if the name is unknown or rejected. This is not confirmation of a successful effect on the server. The form with target first queues the target, then dispatches the action. Compact forms with target=0/-1 search for a character using filters; explicit serial is used directly. The last flag UO.Wait/waitTarget enables waiting for the target queue to be consumed up to 1000 ms; when the timeout occurs, 0 is returned and the queue is cleared. The flag is not a duration in milliseconds.

<a id="api-uo-castability"></a>
### [UO.CastAbility](EN-UO-Topic-magic#uo-castability)

[Magic](EN-UO-Topic-magic)

Activates a weapon ability by its name or numeric ID. CastAbility is an alias of UseAbility. Returns 0 if ID is invalid/no character; Accepting a request does not guarantee a successful hit on the server.

<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](EN-UO-Topic-magic#uo-casttoobject)

[Magic](EN-UO-Topic-magic)

Queues/sets the object target and submits the spell through the ClassicUO cast bridge. The target UO.Wait is cancelled when the cast request itself is rejected so a failed `CastToObject` does not leave a stale target trap behind.

<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](EN-UO-Topic-magic#uo-isactivespellability)

[Magic](EN-UO-Topic-magic)

Returns true if the specified spell or ability is currently active on the character, otherwise false .

<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](EN-UO-Topic-magic#uo-ticksspell)

[Magic](EN-UO-Topic-magic)

Returns the stored value of UO.Timer at the time the cast request was accepted. The unit is a tenth of a second; does not confirm the result of the spell.
