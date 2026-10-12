[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API - Hidden Objects

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](EN-UO-Topic-search#uo-addfindlist)

[Search](EN-UO-Topic-search)

Adds the properties of the item to be searched to the specified list.

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](EN-UO-Topic-search#uo-clearfindlist)

[Search](EN-UO-Topic-search)

Clears the specified search set.

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](EN-UO-Topic-search#uo-deletefindlist)

[Search](EN-UO-Topic-search)

Removes the specified properties from the specified search set.

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](EN-UO-Topic-search#uo-findanytype)

[Search](EN-UO-Topic-search)

Searches for the nearest loaded CHARACTER (mobile) by one or more body/graphic. This implementation does not sort through items, gold, and container contents. Returns serial, or 0 if there is no result. Accepts 2 to 32 arguments: distance and up to 31 values ​​type; a combined mask in a string/array is supported. Distance and Ignore are taken into account, results are sorted by distance and serial; your character is not automatically excluded. This is not an array of results.

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](EN-UO-Topic-search#uo-findatcoord)

[Search](EN-UO-Topic-search)

Searches for all objects at the specified world coordinates ( X , Y ) and returns ID of the last object found.

<a id="api-uo-findcount"></a>
### [UO.FindCount](EN-UO-Topic-search#uo-findcount)

[Search](EN-UO-Topic-search)

Returns the number of items found since the last call to FindType , FindTypeEx or FindTypesArrayEx .

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](EN-UO-Topic-search#uo-findfullquantity)

[Search](EN-UO-Topic-search)

Returns the total number of items found since the last search, including the contents of stacks.

<a id="api-uo-findlist"></a>
### [UO.FindList](EN-UO-Topic-search#uo-findlist)

[Search](EN-UO-Topic-search)

Resolves the named list created in runtime state, then executes the same Search Core used by FindType/FindNotoriety. The list name is not treated as a numeric type string.

<a id="api-uo-findman"></a>
### [UO.FindMan](EN-UO-Topic-search-Part-2#uo-findman)

[Search](EN-UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](EN-UO-Topic-search-Part-2#uo-findnotoriety)

[Search](EN-UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](EN-UO-Topic-search-Part-2#uo-findquantity)

[Search](EN-UO-Topic-search)

Returns the stack size (count) of the last item found.

<a id="api-uo-findtype"></a>
### [UO.FindType](EN-UO-Topic-search-Part-2#uo-findtype)

[Search](EN-UO-Topic-search)

Runs the shared Search Core against the requested type/color/container and optional distance/notoriety/nearest filters. Ignore, FindDistance and FindVertical are respected when the overload does not replace them explicitly.

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](EN-UO-Topic-search-Part-2#uo-findtypeex)

[Search](EN-UO-Topic-search)

Searches for objects with the specified type ObjType and color Color in the given Container .

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](EN-UO-Topic-search-Part-2#uo-findvertical)

[Search](EN-UO-Topic-search)

Gets or sets the shared vertical tolerance used by ground-based Search Core operations such as `FindType`, `FindTypeEx` and `FindTypesArrayEx` when an overload does not provide its own explicit Z limit. Default profile/runtime value is **2**.

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](EN-UO-Topic-search-Part-2#uo-getfindedlist)

[Search](EN-UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](EN-UO-Topic-search-Part-2#uo-infofindlist)

[Search](EN-UO-Topic-search)

Prints the contents of the local list AddFindList separated by |. Doesn't start a hidden object search.
