[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API - Equipment Operations

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-dress"></a>
### [UO.Dress](EN-UO-Topic-character#uo-dress)

[Character](EN-UO-Topic-character)

Restores a previously saved named clothing set.


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset)

[Character](EN-UO-Topic-character)

Restores a set of clothes saved by calling UO.SetDress() without a name.


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed)

[Character](EN-UO-Topic-character)

Reads or sets the pause between dressing/undressing operations in the current runtime. Helps to avoid sending a series of actions too quickly for server rules.


<a id="api-uo-equip"></a>
### [UO.Equip](EN-UO-Topic-character#uo-equip)

[Character](EN-UO-Topic-character)

Equips the selected item to the specified layer of your character.


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](EN-UO-Topic-character#uo-equipdressset)

[Character](EN-UO-Topic-character)

Alternate name DressSavedSet: Restores the same unnamed set of clothes.


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](EN-UO-Topic-character#uo-equipitems)

[Character](EN-UO-Topic-character)

Equip one item or an array of items. The layer of each item is determined by its wearable data, so the item can be put on from a backpack.


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](EN-UO-Topic-character#uo-equiplastweapon)

[Character](EN-UO-Topic-character)

Requests re-equipment of the last saved right and left hand items.


<a id="api-uo-equipt"></a>
### [UO.EquipT](EN-UO-Topic-character#uo-equipt)

[Character](EN-UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](EN-UO-Topic-character-Part-2#uo-getequipment)

[Character](EN-UO-Topic-character)

Reads the list of equipment on non-zero object layers.


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](EN-UO-Topic-items#uo-getlayer)

[Items](EN-UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](EN-UO-Topic-world-geometry#uo-getlayercount)

[World & Geometry](EN-UO-Topic-world-geometry)

Counts non-earth geometry records in one cell.


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](EN-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Character](EN-UO-Topic-character)

Generates a short text of the object's name and health.


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](EN-UO-Topic-world-geometry#uo-gettilelayer)

[World & Geometry](EN-UO-Topic-world-geometry)

Reads the equipment layer number from the tiledata entry.


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](EN-UO-Topic-character-Part-4#uo-objatlayer)

[Character](EN-UO-Topic-character)

Finds an item on the specified layer of your own character's equipment.


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

Reads an item/container in the specified layer for the specified loaded character.

Returns the serial number (ID) of the item equipped in the specified layer of the given mobile.

<a id="api-uo-setdress"></a>
### [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress)

[Character](EN-UO-Topic-character)

Remembers currently worn clothing and armor for subsequent restoration.


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](EN-UO-Topic-character-Part-4#uo-setdressspeed)

[Character](EN-UO-Topic-character)

Sets a pause between requests to change clothes.


<a id="api-uo-undress"></a>
### [UO.Undress](EN-UO-Topic-character-Part-5#uo-undress)

[Character](EN-UO-Topic-character)

Removes clothing and armor from layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hands, hair, beard, backpack, mount and bank are not affected.


<a id="api-uo-unequip"></a>
### [UO.Unequip](EN-UO-Topic-character-Part-5#uo-unequip)

[Character](EN-UO-Topic-character)

Removes his item from the specified layer into his own backpack.


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems)

[Character](EN-UO-Topic-character)

Takes the listed personal items into the backpack. ID of someone else's item does not remove your item from the same layer.


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](EN-UO-Topic-character-Part-5#uo-unsetdress)

[Character](EN-UO-Topic-character)

Deletes an entry for a named set of clothes without removing the items.


<a id="api-uo-wearitem"></a>
### [UO.WearItem](EN-UO-Topic-character-Part-5#uo-wearitem)

[Character](EN-UO-Topic-character)

Equips the selected item to your character's number layer.
