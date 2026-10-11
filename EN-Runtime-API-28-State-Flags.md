[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Runtime API — Status flags

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-alive"></a>
### [UO.Alive](EN-UO-Topic-character#uo-alive)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-dead"></a>
### [UO.Dead](EN-UO-Topic-character#uo-dead)

[Character](EN-UO-Topic-character)

Returns true if the character is dead, false otherwise.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](EN-UO-Topic-character#uo-getalive)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getdead"></a>
### [UO.GetDead](EN-UO-Topic-character#uo-getdead)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](EN-UO-Topic-character-Part-2#uo-gethidden)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](EN-UO-Topic-character-Part-2#uo-getpoisoned)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-hidden"></a>
### [UO.Hidden](EN-UO-Topic-character-Part-2#uo-hidden)

[Character](EN-UO-Topic-character)

mobile is hidden, use IsHidden .

<a id="api-uo-isalive"></a>
### [UO.IsAlive](EN-UO-Topic-character-Part-3#uo-isalive)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-isdead"></a>
### [UO.IsDead](EN-UO-Topic-character-Part-3#uo-isdead)

[Character](EN-UO-Topic-character)

mobile is dead, false otherwise.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](EN-UO-Topic-character-Part-3#uo-ishidden)

[Character](EN-UO-Topic-character)

mobile is hidden (invisible), false otherwise.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](EN-UO-Topic-character-Part-3#uo-ispoisoned)

[Character](EN-UO-Topic-character)

mobile is poisoned, false otherwise.

<a id="api-uo-poison"></a>
### [UO.Poison](EN-UO-Topic-character-Part-3#uo-poison)

[Character](EN-UO-Topic-character)

Applies Skill Poisoning to the poison bottle and object.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](EN-UO-Topic-character-Part-3#uo-poisoned)

[Character](EN-UO-Topic-character)

Returns true if own character is currently poisoned, otherwise false .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](EN-UO-Topic-character-Part-4#uo-ticksdead)

[Character](EN-UO-Topic-character)

On first read in the death state, stores UO.Timer and returns that label. These are tenths of a second, not the duration from the moment of death; the absence of a recorded death gives 0.
