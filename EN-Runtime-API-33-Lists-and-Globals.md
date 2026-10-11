[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Lists and globals

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](EN-API-UO-ClearBadLocationList)

[Search](EN-UO-Topic-search)

Clears the list of impassable points used by pathfinder.

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](EN-API-UO-ClearBadObjectList)

[Search](EN-UO-Topic-search)

Clears the list of impassable objects used by pathfinder.

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](EN-API-UO-GetGlobal)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Returns the value of the global variable VarName from the specified GlobalRegion .

<a id="api-uo-glistclear"></a>
### [UO.GListClear](EN-API-UO-GListClear)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Clears the local list of name/value pairs for the given runtime. Does not clear game containers or global variables of other processes.

<a id="api-uo-glistget"></a>
### [UO.GListGet](EN-API-UO-GListGet)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Returns a value by name from the local GList, comparing names in a case-insensitive manner. If there is no name, returns 0.

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](EN-API-UO-GListPosName)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Returns the name of the GList element at index from 0. An unreachable index returns an empty string.

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](EN-API-UO-GListPosValue)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Returns the value of the GList element at index from 0. An unreachable index returns 0.

<a id="api-uo-glistset"></a>
### [UO.GListSet](EN-API-UO-GListSet)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Adds a name/value pair to the local GList or replaces the value of an existing name. Name comparison is case-insensitive.

<a id="api-uo-glistsize"></a>
### [UO.GListSize](EN-API-UO-GListSize)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Returns the number of name/value pairs in the local GList.

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](EN-API-UO-PartyMembersList)

[Party](EN-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](EN-API-UO-SetGlobal)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Sets the value of a global variable in the specified scope.
