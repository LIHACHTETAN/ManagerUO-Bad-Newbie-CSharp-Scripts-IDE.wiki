[Українська](Runtime-API-02-Item-Use) · [Русский](RU-Runtime-API-02-Item-Use) · [English](EN-Runtime-API-02-Item-Use) · [Deutsch](DE-Runtime-API-02-Item-Use) · [Français](FR-Runtime-API-02-Item-Use) · [Italiano](IT-Runtime-API-02-Item-Use) · [Español](ES-Runtime-API-02-Item-Use) · [繁體中文](ZH-TW-Runtime-API-02-Item-Use) · [日本語](JA-Runtime-API-02-Item-Use) · [한국어](KO-Runtime-API-02-Item-Use)

# Runtime API - Using Items

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-useitemonmobile"></a>
### [UO.UseItemOnMobile](EN-UO-Topic-items-Part-2#uo-useitemonmobile)

[Items](EN-UO-Topic-items)

Prepares the character's target and uses the item.


<a id="api-uo-useobject"></a>
### [UO.UseObject](EN-UO-Topic-items-Part-2#uo-useobject)

[Items](EN-UO-Topic-items)

Requests the use of an object by serial. Bridge calls GameActions.DoubleClick; The item is not searched by type.


<a id="api-uo-usetype"></a>
### [UO.UseType](EN-UO-Topic-items-Part-2#uo-usetype)

[Items](EN-UO-Topic-items)

Finds one item of the desired graphic/type and applies it. For example, drink a potion from a backpack, open a nearby backpack, or use an item from a selected container. This command does not search for or move the character. If the item requires a target cursor, the target must be prepared separately.
