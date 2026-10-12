[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API - Character Stats

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-armor"></a>
### [UO.Armor](EN-UO-Topic-character#uo-armor)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](EN-UO-Topic-client-ui#uo-clientmarkchar)

[Client UI](EN-UO-Topic-client-ui)

Updates client saved target: actionIndex=1 - LastTarget, 2 - LastAttack, 3 - both. Other values ​​report an error. The label update itself does not attack or respond to the server target.

<a id="api-uo-dex"></a>
### [UO.Dex](EN-UO-Topic-character#uo-dex)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](EN-UO-Topic-character#uo-dexterity)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](EN-UO-Topic-character#uo-getarmor)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](EN-UO-Topic-character#uo-getarstatus)

[Character](EN-UO-Topic-character)

Returns the auto-reconnection status for the current character: true - enabled, false - disabled.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](EN-UO-Topic-client-connection#uo-getcharslistforshard)

[Client & Connection](EN-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](EN-UO-Topic-character#uo-getdexterity)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](EN-UO-Topic-character-Part-2#uo-gethp)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](EN-UO-Topic-character-Part-2#uo-getintelligence)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](EN-UO-Topic-character-Part-2#uo-getlife)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](EN-UO-Topic-character-Part-2#uo-getluck)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getmana"></a>
### [UO.GetMana](EN-UO-Topic-character-Part-2#uo-getmana)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](EN-UO-Topic-character-Part-2#uo-getmaxhp)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](EN-UO-Topic-character-Part-2#uo-getmaxlife)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](EN-UO-Topic-character-Part-2#uo-getmaxmana)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](EN-UO-Topic-character-Part-2#uo-getmaxstam)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](EN-UO-Topic-character-Part-2#uo-getmaxstamina)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](EN-UO-Topic-character-Part-2#uo-getmaxweight)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](EN-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](EN-UO-Topic-character-Part-3#uo-getstam)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](EN-UO-Topic-character-Part-3#uo-getstamina)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](EN-UO-Topic-character-Part-3#uo-getstatus)

[Character](EN-UO-Topic-character)

p>Sends a request about the state of the creature.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](EN-UO-Topic-character-Part-3#uo-getstrength)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](EN-UO-Topic-character-Part-3#uo-getweight)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](EN-UO-Topic-character-Part-3#uo-hp)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](EN-UO-Topic-character-Part-3#uo-intelligence)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](EN-UO-Topic-mobiles#uo-isnpc)

[Characters and creatures](EN-UO-Topic-mobiles)

Returns true if the specified object is a mobile (NPC or player character), false otherwise.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](EN-UO-Topic-character-Part-3#uo-laststatusx)

[Character](EN-UO-Topic-character)

Returns the game X coordinate of the object stored as LastStatus. This is not the coordinate of the status window on the screen.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](EN-UO-Topic-character-Part-3#uo-laststatusy)

[Character](EN-UO-Topic-character)

Returns the game Y coordinate of the object LastStatus; not the position of the status window.

<a id="api-uo-life"></a>
### [UO.Life](EN-UO-Topic-character-Part-3#uo-life)

[Character](EN-UO-Topic-character)

This is actually a call to GetHP with the Self parameter.

<a id="api-uo-luck"></a>
### [UO.Luck](EN-UO-Topic-character-Part-3#uo-luck)

[Character](EN-UO-Topic-character)

Returns the character's current Luck value (from extended status information).

<a id="api-uo-mana"></a>
### [UO.Mana](EN-UO-Topic-character-Part-3#uo-mana)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](EN-UO-Topic-character-Part-3#uo-maxhp)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](EN-UO-Topic-character-Part-3#uo-maxlife)

[Character](EN-UO-Topic-character)

mobiles, use GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](EN-UO-Topic-character-Part-3#uo-maxmana)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](EN-UO-Topic-character-Part-3#uo-maxstam)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](EN-UO-Topic-character-Part-4#uo-maxstamina)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](EN-UO-Topic-character-Part-4#uo-maxweight)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](EN-UO-Topic-character-Part-4#uo-setarstatus)

[Character](EN-UO-Topic-character)

Enables or disables automatic reconnection for the current character.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](EN-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](EN-UO-Topic-character-Part-4#uo-stam)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](EN-UO-Topic-character-Part-4#uo-stamina)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](EN-UO-Topic-character-Part-4#uo-strength)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](EN-UO-Topic-character-Part-5#uo-weight)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
