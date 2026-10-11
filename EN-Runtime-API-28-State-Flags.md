[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Runtime API — Status flags

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-alive"></a>
### [UO.Alive](EN-API-UO-Alive)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-dead"></a>
### [UO.Dead](EN-API-UO-Dead)

[Character](EN-UO-Topic-character)

Returns true if the character is dead, false otherwise.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](EN-API-UO-GetAlive)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getdead"></a>
### [UO.GetDead](EN-API-UO-GetDead)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](EN-API-UO-GetHidden)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](EN-API-UO-GetPoisoned)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-hidden"></a>
### [UO.Hidden](EN-API-UO-Hidden)

[Character](EN-UO-Topic-character)

mobile is hidden, use IsHidden .

<a id="api-uo-isalive"></a>
### [UO.IsAlive](EN-API-UO-IsAlive)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-isdead"></a>
### [UO.IsDead](EN-API-UO-IsDead)

[Character](EN-UO-Topic-character)

mobile is dead, false otherwise.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](EN-API-UO-IsHidden)

[Character](EN-UO-Topic-character)

mobile is hidden (invisible), false otherwise.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](EN-API-UO-IsPoisoned)

[Character](EN-UO-Topic-character)

mobile is poisoned, false otherwise.

<a id="api-uo-poison"></a>
### [UO.Poison](EN-API-UO-Poison)

[Character](EN-UO-Topic-character)

Applies Skill Poisoning to the poison bottle and object.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](EN-API-UO-Poisoned)

[Character](EN-UO-Topic-character)

Returns true if own character is currently poisoned, otherwise false .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](EN-API-UO-TicksDead)

[Character](EN-UO-Topic-character)

On first read in the death state, stores UO.Timer and returns that label. These are tenths of a second, not the duration from the moment of death; the absence of a recorded death gives 0.
