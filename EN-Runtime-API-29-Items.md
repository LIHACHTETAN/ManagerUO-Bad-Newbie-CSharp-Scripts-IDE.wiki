[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API - Items

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addtype"></a>
### [UO.AddType](EN-UO-Topic-items#uo-addtype)

[Items](EN-UO-Topic-items)

The list of types is located in the Object Types tab.

<a id="api-uo-count"></a>
### [UO.Count](EN-UO-Topic-search#uo-count)

[Search](EN-UO-Topic-search)

Searches for items of type ObjType in the character's backpack (top level only, no subcontainers) and returns the total count including stacks ( FindFullQuantity ).

<a id="api-uo-countex"></a>
### [UO.CountEx](EN-UO-Topic-search#uo-countex)

[Search](EN-UO-Topic-search)

Searches for items with type ObjType and color Color in the specified Container (top level only, no subcontainers) and returns the total count including stacks ( FindFullQuantity ).

<a id="api-uo-countground"></a>
### [UO.CountGround](EN-UO-Topic-search#uo-countground)

[Search](EN-UO-Topic-search)

Searches for items of type ObjType on the ground and returns the total count including stacks ( FindFullQuantity ).

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](EN-UO-Topic-items#uo-deleteobject)

[Items](EN-UO-Topic-items)

Removes the stored object name from the runtime table. Does not remove the item from the game world. If there is no name, it reports this.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](EN-UO-Topic-items#uo-dragitem)

[Items](EN-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](EN-UO-Topic-conversion-compatibility#uo-euo2type)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Decodes the letter entry EasyUO into a numeric identifier. Both commands use DecodeEasyUoId; the result is an int, not a hex string.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](EN-UO-Topic-search-Part-2#uo-getfounditems)

[Search](EN-UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](EN-UO-Topic-items#uo-getserial)

[Items](EN-UO-Topic-items)

Returns the object parameter (by default - the player character) - series.

<a id="api-uo-gettype"></a>
### [UO.GetType](EN-UO-Topic-items#uo-gettype)

[Items](EN-UO-Topic-items)

Returns the art type (art ID) of the object with the specified ObjID .

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](EN-UO-Topic-files-json-data#uo-getwordcount)

[Files / JSON / Data](EN-UO-Topic-files-json-data)

Returns the number of non-empty parts of a string. Without delimiter, the delimiters are whitespace characters; an explicitly specified non-empty string is used as the exact delimiter.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](EN-UO-Topic-items#uo-isobjectexists)

[Items](EN-UO-Topic-items)

Returns true if the object with the specified ID exists in the local object cache, otherwise false .

<a id="api-uo-lastobject"></a>
### [UO.LastObject](EN-UO-Topic-items#uo-lastobject)

[Items](EN-UO-Topic-items)

Returns the serial number (ID) of the last object that was used via UseObject, UseType or similar methods.

<a id="api-uo-linecount"></a>
### [UO.LineCount](EN-UO-Topic-journal#uo-linecount)

[Journal](EN-UO-Topic-journal)

Returns the number of matches found by the last call to InJournal or InJournalBetweenTimes .

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](EN-UO-Topic-journal#uo-linemsgtype)

[Journal](EN-UO-Topic-journal)

Returns the message type of the last log entry found.

<a id="api-uo-linetype"></a>
### [UO.LineType](EN-UO-Topic-journal#uo-linetype)

[Journal](EN-UO-Topic-journal)

Returns the type code of the last log entry found.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](EN-UO-Topic-items#uo-makefakeitem)

[Items](EN-UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](EN-UO-Topic-items-Part-2#uo-receiveobjectname)

[Items](EN-UO-Topic-items)

Sends a single click on an object to request a name. If timeout is specified, waits for a non-empty name to appear until this period, checking at least 25 ms; timeout in milliseconds. Without the second argument there is no long wait. The command does not return anything; read the name with GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](EN-UO-Topic-search-Part-2#uo-setbadobject)

[Search](EN-UO-Topic-search)

Marks objects of the given type and color as impassable within the specified radius for the pathfinding system.
