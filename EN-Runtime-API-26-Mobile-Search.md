[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# Runtime API - Search for characters

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](EN-UO-Topic-search#uo-findbynotoriety)

[Search](EN-UO-Topic-search)

Searches for a loaded character by distance and notoriety mask. Returns serial or 0. Accepts 2 to 32 arguments: distance and up to 31 notoriety values. The mask can also be passed as a string or an array; General search filters are applied.

<a id="api-uo-findmobile"></a>
### [UO.FindMobile](EN-UO-Topic-search-Part-2#uo-findmobile)

Finds one closest loaded character/creature using joint string filters. The player himself is excluded.

Searches loaded ClassicUO mobiles with progressively narrower state/range/vertical/direction/kind filters. The zero-argument form is equivalent to all filters set to 'all'. Returns the selected mobile serial or 0 when no mobile matches.
