[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API - Equipment Operations

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-dress"></a>
### [UO.Dress](EN-UO-Topic-character#uo-dress)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](EN-UO-Topic-character#uo-equip)

[Character](EN-UO-Topic-character)

The layer is checked before moving the item and must match the actual equipment layer of the item. An unsuitable object will not be picked up.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](EN-UO-Topic-character#uo-equipdressset)

[Character](EN-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](EN-UO-Topic-character#uo-equipitems)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](EN-UO-Topic-character#uo-equiplastweapon)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](EN-UO-Topic-character#uo-equipt)

[Character](EN-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](EN-UO-Topic-character-Part-2#uo-getequipment)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](EN-UO-Topic-items#uo-getlayer)

[Items](EN-UO-Topic-items)

Returns the equipment layer on which the object with ObjID is located.

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](EN-UO-Topic-world-geometry#uo-getlayercount)

[World & Geometry](EN-UO-Topic-world-geometry)

Returns the number of static layers at the specified map position ( X , Y ) in world WorldNum .

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](EN-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Character](EN-UO-Topic-character)

Returns the mobile status string with ObjID.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](EN-UO-Topic-world-geometry#uo-gettilelayer)

[World & Geometry](EN-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](EN-UO-Topic-character-Part-4#uo-objatlayer)

[Character](EN-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

Reads an item/container in the specified layer for the specified loaded character.

Returns the serial number (ID) of the item equipped in the specified layer of the given mobile.

<a id="api-uo-setdress"></a>
### [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](EN-UO-Topic-character-Part-4#uo-setdressspeed)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](EN-UO-Topic-character-Part-5#uo-undress)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](EN-UO-Topic-character-Part-5#uo-unequip)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](EN-UO-Topic-character-Part-5#uo-unsetdress)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](EN-UO-Topic-character-Part-5#uo-wearitem)

[Character](EN-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
