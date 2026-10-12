[Українська](Runtime-API-07-Identification) · [Русский](RU-Runtime-API-07-Identification) · [English](EN-Runtime-API-07-Identification) · [Deutsch](DE-Runtime-API-07-Identification) · [Français](FR-Runtime-API-07-Identification) · [Italiano](IT-Runtime-API-07-Identification) · [Español](ES-Runtime-API-07-Identification) · [繁體中文](ZH-TW-Runtime-API-07-Identification) · [日本語](JA-Runtime-API-07-Identification) · [한국어](KO-Runtime-API-07-Identification)

# Runtime API — Identification

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](EN-UO-Topic-character#uo-charactertitle)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-charname"></a>
### [UO.CharName](EN-UO-Topic-character#uo-charname)

[Character](EN-UO-Topic-character)

Returns the name of the current character.

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](EN-UO-Topic-character#uo-chartitle)

[Character](EN-UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](EN-UO-Topic-character-Part-2#uo-getrace)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getsex"></a>
### [UO.GetSex](EN-UO-Topic-character-Part-3#uo-getsex)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-info"></a>
### [UO.Info](EN-UO-Topic-diagnostics-introspection#uo-info)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Without an argument, enables local targeting to select a loaded item or character. After selection, the C# Object Information window opens and displays the information in the log. The Info(serial) form immediately displays text about the specified object in the log and does not open the inspector. If interactive selection is not available, the form without an argument uses lasttarget. For land and static tiles use InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](EN-UO-Topic-diagnostics-introspection#uo-infocolor)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Logs the object's color in hexadecimal 0xHHHH. Without an argument, lasttarget is used; there is no return value.

<a id="api-uo-race"></a>
### [UO.Race](EN-UO-Topic-character-Part-4#uo-race)

[Character](EN-UO-Topic-character)

Returns the character's race as a numeric value (from the extended status information).

<a id="api-uo-sex"></a>
### [UO.Sex](EN-UO-Topic-character-Part-4#uo-sex)

[Character](EN-UO-Topic-character)

Returns the gender of the current character.
