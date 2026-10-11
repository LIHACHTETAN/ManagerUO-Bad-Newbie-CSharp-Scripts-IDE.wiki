[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API - Character Stats

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-armor"></a>
### [UO.Armor](EN-API-UO-Armor)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](EN-API-UO-CharPrint)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](EN-API-UO-ClientMarkChar)

[Client UI](EN-UO-Topic-client-ui)

Updates client saved target: actionIndex=1 - LastTarget, 2 - LastAttack, 3 - both. Other values ​​report an error. The label update itself does not attack or respond to the server target.

<a id="api-uo-dex"></a>
### [UO.Dex](EN-API-UO-Dex)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](EN-API-UO-Dexterity)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](EN-API-UO-GetArmor)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](EN-API-UO-GetARStatus)

[Character](EN-UO-Topic-character)

Returns the auto-reconnection status for the current character: true - enabled, false - disabled.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](EN-API-UO-GetCharsListForShard)

[Client & Connection](EN-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](EN-API-UO-GetDexterity)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](EN-API-UO-GetHP)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](EN-API-UO-GetIntelligence)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](EN-API-UO-GetLife)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](EN-API-UO-GetLuck)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getmana"></a>
### [UO.GetMana](EN-API-UO-GetMana)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](EN-API-UO-GetMaxHP)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](EN-API-UO-GetMaxLife)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](EN-API-UO-GetMaxMana)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](EN-API-UO-GetMaxStam)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](EN-API-UO-GetMaxStamina)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](EN-API-UO-GetMaxWeight)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](EN-API-UO-GetPauseScriptOnDisconnectStatus)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](EN-API-UO-GetStam)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](EN-API-UO-GetStamina)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](EN-API-UO-GetStatus)

[Character](EN-UO-Topic-character)

p>Sends a request about the state of the creature.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](EN-API-UO-GetStrength)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](EN-API-UO-GetWeight)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](EN-API-UO-HP)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](EN-API-UO-Intelligence)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](EN-API-UO-IsNpc)

[Characters and creatures](EN-UO-Topic-mobiles)

Returns true if the specified object is a mobile (NPC or player character), false otherwise.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](EN-API-UO-LastStatusX)

[Character](EN-UO-Topic-character)

Returns the game X coordinate of the object stored as LastStatus. This is not the coordinate of the status window on the screen.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](EN-API-UO-LastStatusY)

[Character](EN-UO-Topic-character)

Returns the game Y coordinate of the object LastStatus; not the position of the status window.

<a id="api-uo-life"></a>
### [UO.Life](EN-API-UO-Life)

[Character](EN-UO-Topic-character)

This is actually a call to GetHP with the Self parameter.

<a id="api-uo-luck"></a>
### [UO.Luck](EN-API-UO-Luck)

[Character](EN-UO-Topic-character)

Returns the character's current Luck value (from extended status information).

<a id="api-uo-mana"></a>
### [UO.Mana](EN-API-UO-Mana)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](EN-API-UO-MaxHP)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](EN-API-UO-MaxLife)

[Character](EN-UO-Topic-character)

mobiles, use GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](EN-API-UO-MaxMana)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](EN-API-UO-MaxStam)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](EN-API-UO-MaxStamina)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](EN-API-UO-MaxWeight)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](EN-API-UO-SetARStatus)

[Character](EN-UO-Topic-character)

Enables or disables automatic reconnection for the current character.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](EN-API-UO-SetPauseScriptOnDisconnectStatus)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](EN-API-UO-Stam)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](EN-API-UO-Stamina)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](EN-API-UO-Strength)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](EN-API-UO-Weight)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
