[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API - Hidden Objects

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](EN-UO-Topic-search#uo-addfindlist)

[Search](EN-UO-Topic-search)

Adds the type/hue rule to the named set for UO.FindList. The set allows you to repeatedly search for several types of objects or mobiles and set the priority of the types by the order of addition.


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](EN-UO-Topic-search#uo-clearfindlist)

[Search](EN-UO-Topic-search)

Removes the definitions of one named search set or all sets AddFindList of the current runtime. Used before re-configuring filters to prevent rules from piling up.


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](EN-UO-Topic-search#uo-deletefindlist)

[Search](EN-UO-Topic-search)

Removes all definitions that match the specified list, list/type, or list/type/color prefix. Allows you to remove one type of item or a specific hue, while maintaining the rest of the set rules.


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](EN-UO-Topic-search#uo-findanytype)

[Search](EN-UO-Topic-search)

Finds the nearest loaded mobile with one of the given body graphic. Used to search for a specific type of creature. This command does not look for items in the chest or on the ground: they require FindType/FindList.


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](EN-UO-Topic-search#uo-findatcoord)

[Search](EN-UO-Topic-search)

Searches for loaded world objects on one exact X/Y tile of the current map.


<a id="api-uo-findcount"></a>
### [UO.FindCount](EN-UO-Topic-search#uo-findcount)

[Search](EN-UO-Topic-search)

Reads the number of ones in the specified stack if ID is passed. The form without arguments retains a separate meaning: the number of objects of the last search.


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](EN-UO-Topic-search#uo-findfullquantity)

[Search](EN-UO-Topic-search)

Reads the total number of units in the last search snapshot.


<a id="api-uo-findlist"></a>
### [UO.FindList](EN-UO-Topic-search#uo-findlist)

[Search](EN-UO-Topic-search)

Searches for downloaded items or mobiles across multiple type/hue. Returns the first serial as a string and stores the entire ordered result for FindItem, FindCount and GetFoundItems.


<a id="api-uo-findman"></a>
### [UO.FindMan](EN-UO-Topic-search-Part-2#uo-findman)

[Search](EN-UO-Topic-search)

Finds one serial by notoriety, distance, height, body and hue. Used to pre-select a target without automatic attack.


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](EN-UO-Topic-search-Part-2#uo-findnotoriety)

[Search](EN-UO-Topic-search)

Searches for another mobile based on one body/type and allowed notoriety. Suitable when you need a certain kind of character with the right attitude; advanced shapes allow you to limit radius, height and hue. This is only an object selection, not an attack.


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](EN-UO-Topic-search-Part-2#uo-findquantity)

[Search](EN-UO-Topic-search)

Reads the current quantity in the first search result.


<a id="api-uo-findtype"></a>
### [UO.FindType](EN-UO-Topic-search-Part-2#uo-findtype)

[Search](EN-UO-Topic-search)

Searches among items and characters already downloaded by the client. You can search by type, color, container, distance and additional filters. The result is a hex string serial of the selected object; an empty string means no match. The command itself does not open containers, does not pick up an item, and does not attack the found target.


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](EN-UO-Topic-search-Part-2#uo-findtypeex)

[Search](EN-UO-Topic-search)

Searches for one graphic and color in a container or on the ground and returns one found ID.


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](EN-UO-Topic-search-Part-2#uo-findvertical)

[Search](EN-UO-Topic-search)

Reads or modifies the allowed height difference in the default search.


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](EN-UO-Topic-search-Part-2#uo-getfindedlist)

[Search](EN-UO-Topic-search)

Creates a copy of the list ID of the last normal search.


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](EN-UO-Topic-search-Part-2#uo-infofindlist)

[Search](EN-UO-Topic-search)

Prints the contents of the local list AddFindList separated by |. Doesn't start a hidden object search.
