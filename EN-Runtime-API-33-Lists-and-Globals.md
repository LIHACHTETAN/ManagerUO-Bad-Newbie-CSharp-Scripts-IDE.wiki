[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Lists and globals

## Shared persistent globals


Both forms of `UO.SetGlobal` and `UO.GetGlobal` use one persistent cross-process store. Scripts, C# macros, and chat commands in every Manager, Full_Client, and Client profile see the same values.

Manager stores it at `Manager/Game Manager/CSharp/globals.json`. A standalone client uses a sibling `Manager` folder when present, otherwise `<client folder>/Game Manager/CSharp/globals.json`. Writes are atomic and every read obtains fresh data.

Key case matters. The short form and `(globalRegion, varName)` form are distinct keys in the same store. A missing key returns `"N/A"` in either form; restoring a checkpoint cannot roll back a newer value from another profile.


[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](EN-UO-Topic-search#uo-clearbadlocationlist)

[Search](EN-UO-Topic-search)

Deletes all pairs saved by SetBadLocation.


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](EN-UO-Topic-search#uo-clearbadobjectlist)

[Search](EN-UO-Topic-search)

Removes all type/hue/radius rules added by SetBadObject in the current runtime.


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](EN-UO-Topic-profiles-configuration#uo-getglobal)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Returns the value of the global variable VarName from the specified GlobalRegion .

<a id="api-uo-glistclear"></a>
### [UO.GListClear](EN-UO-Topic-profiles-configuration#uo-glistclear)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Clears the entire temporary list before a new series of actions.


<a id="api-uo-glistget"></a>
### [UO.GListGet](EN-UO-Topic-profiles-configuration#uo-glistget)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Reads a value from a temporary list by rule or counter name.


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](EN-UO-Topic-profiles-configuration#uo-glistposname)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Reads the record name by its position to enumerate the rules.


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](EN-UO-Topic-profiles-configuration#uo-glistposvalue)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Reads the value of an entry by position, for example graphic, from a pre-populated list.


<a id="api-uo-glistset"></a>
### [UO.GListSet](EN-UO-Topic-profiles-configuration#uo-glistset)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Writes a named value to a temporary list: for example, graphic loot rules or a counter for processed items.


<a id="api-uo-glistsize"></a>
### [UO.GListSize](EN-UO-Topic-profiles-configuration#uo-glistsize)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Counts named entries in a temporary list to check for emptiness or limit brute force.


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](EN-UO-Topic-party#uo-partymemberslist)

[Party](EN-UO-Topic-party)

Bridge filters out non-empty Party.Members entries and stores them serial in list order.


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](EN-UO-Topic-profiles-configuration#uo-setglobal)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Sets the value of a global variable in the specified scope.


[UO.SetGlobalShared](EN-API-UO-SetGlobalShared)


[UO.GetGlobalShared](EN-API-UO-GetGlobalShared)
