[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# Runtime API - World and client

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](EN-UO-Topic-client-ui#uo-activatehandle)

[Client UI](EN-UO-Topic-client-ui)

Requests Windows/SDL to bring the current client window to the front. There are no arguments or results. This is a window command, not an item, skill, or target application; actual focus depends on the window system.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](EN-UO-Topic-multis-houses#uo-getmultiallparts)

[Multis & Houses](EN-UO-Topic-multis-houses)

Reads records of a component of one house.


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](EN-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multis & Houses](EN-UO-Topic-multis-houses)

Reads the components of houses in the specified world cell.


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](EN-UO-Topic-multis-houses#uo-getmultis)

[Multis & Houses](EN-UO-Topic-multis-houses)

List of loaded objects recognized by the client as home/multi.


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](EN-UO-Topic-world-geometry#uo-getworldcell)

[World & Geometry](EN-UO-Topic-world-geometry)

Reads extended ground records, above ground records, and loaded world items in the selected area.


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](EN-UO-Topic-search-Part-2#uo-getworlditems)

[Search](EN-UO-Topic-search)

Returns an array ID of world items or the selected container.


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](EN-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[World & Geometry](EN-UO-Topic-world-geometry)

Checks one transition to an adjacent world cell and returns the passable flag along with the height.


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](EN-UO-Topic-items-Part-2#uo-useworldobject)

[Items](EN-UO-Topic-items)

Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.
