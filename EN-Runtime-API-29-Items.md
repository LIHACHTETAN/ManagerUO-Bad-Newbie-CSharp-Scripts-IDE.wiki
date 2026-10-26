[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API - Items

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addtype"></a>
### [UO.AddType](EN-UO-Topic-items#uoaddtype)

[Items](EN-UO-Topic-items)

Stores a friendly name for the item or body graphic type mobile. For example, after UO.AddType("bandage", 0x0E21) you can search for or use bandages through the name "bandage" without repeating the numeric type on each line. This is setting up a name → Graphic mapping, not creating an item or remembering one specific ID.


<a id="api-uo-count"></a>
### [UO.Count](EN-UO-Topic-search#uocount)

[Search](EN-UO-Topic-search)

Performs a search and summarizes the units of found items.


<a id="api-uo-countex"></a>
### [UO.CountEx](EN-UO-Topic-search#uocountex)

[Search](EN-UO-Topic-search)

Performs a search and summarizes the units of found items.


<a id="api-uo-countground"></a>
### [UO.CountGround](EN-UO-Topic-search#uocountground)

[Search](EN-UO-Topic-search)

Performs a search and summarizes the units of found items.


<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](EN-UO-Topic-items#uodeleteobject)

[Items](EN-UO-Topic-items)

Removes the stored object name from the runtime table.


<a id="api-uo-dragitem"></a>
### [UO.DragItem](EN-UO-Topic-items#uodragitem)

[Items](EN-UO-Topic-items)

Picks up a specific item and remembers it for DropItem this runtime.


<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](EN-UO-Topic-conversion-compatibility#uoeuo2type)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Decodes the EasyUO literal notation in radix 26 with A=0.


<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](EN-UO-Topic-search-Part-2#uogetfounditems)

[Search](EN-UO-Topic-search)

Creates a copy of the list ID of the last normal search.


<a id="api-uo-getserial"></a>
### [UO.GetSerial](EN-UO-Topic-items#uogetserial)

[Items](EN-UO-Topic-items)

Resolves the object's name to its serial and formats serial as a hex string.


<a id="api-uo-gettype"></a>
### [UO.GetType](EN-UO-Topic-items#uogettype)

[Items](EN-UO-Topic-items)

Reads the numeric graphic of an item or character's body.


<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](EN-UO-Topic-files-json-data#uogetwordcount)

[Files / JSON / Data](EN-UO-Topic-files-json-data)

Counts non-empty text fields. Allows you to check the number of coordinates before parsing and determine the boundaries of enumeration of the list.


<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](EN-UO-Topic-items#uoisobjectexists)

[Items](EN-UO-Topic-items)

Checks the presence of a non-deleted object in the client's local world.


<a id="api-uo-lastobject"></a>
### [UO.LastObject](EN-UO-Topic-items#uolastobject)

[Items](EN-UO-Topic-items)

Reads the serial of the last used object.


<a id="api-uo-linecount"></a>
### [UO.LineCount](EN-UO-Topic-journal#uolinecount)

[Journal](EN-UO-Topic-journal)

Reads the number of matching rows from the last search.


<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](EN-UO-Topic-journal#uolinemsgtype)

[Journal](EN-UO-Topic-journal)

Returns the network message type of the selected log entry.


<a id="api-uo-linetype"></a>
### [UO.LineType](EN-UO-Topic-journal#uolinetype)

[Journal](EN-UO-Topic-journal)

Returns the text category of the selected log entry.


<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](EN-UO-Topic-items#uomakefakeitem)

[Items](EN-UO-Topic-items)

Creates or modifies only a local client item.


<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](EN-UO-Topic-items-Part-2#uoreceiveobjectname)

[Items](EN-UO-Topic-items)

Requests the name of an object with a single-click request.


<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](EN-UO-Topic-search-Part-2#uosetbadobject)

[Search](EN-UO-Topic-search)

Excludes from the following routes and queries the paths of cells around loaded world objects selected by graphic and hue.
