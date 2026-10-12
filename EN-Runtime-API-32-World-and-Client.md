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

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a C# array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](EN-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Multis & Houses](EN-UO-Topic-multis-houses)

Searches every currently loaded ClassicUO house/multi and returns components located at the requested world tile. Each component uses the same layout as `GetMultiAllParts`:

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](EN-UO-Topic-multis-houses#uo-getmultis)

[Multis & Houses](EN-UO-Topic-multis-houses)

Returns a serial array of loaded world objects for which the client defines IsHouse. This is an array of numeric identifiers, not Pascal TMultiItem entries. For specific multi components, use GetMultiAllParts.

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](EN-UO-Topic-world-geometry#uo-getworldcell)

[World & Geometry](EN-UO-Topic-world-geometry)

Returns an array of records of land, static, and loaded world items at cell x,y. Without map, the current map is used. Each entry describes the layer type, serial, graphic, coordinates, color, and tiledata properties; This is an array of records, not a string serial.

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](EN-UO-Topic-search-Part-2#uo-getworlditems)

[Search](EN-UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](EN-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[World & Geometry](EN-UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](EN-UO-Topic-items-Part-2#uo-useworldobject)

[Items](EN-UO-Topic-items)

Resolves serial or stored name, then applies the object via UseObject (double click). UseWorldObject is an alias of UserObject. This is not the creation of a new world object.
