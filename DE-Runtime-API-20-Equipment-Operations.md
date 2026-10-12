[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Laufzeit API – Geräteoperationen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-dress"></a>
### [UO.Dress](DE-UO-Topic-character#uo-dress)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](DE-UO-Topic-character#uo-dresssavedset)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](DE-UO-Topic-character#uo-dressspeed)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](DE-UO-Topic-character#uo-equip)

[Charakter](DE-UO-Topic-character)

Der Layer wird vor dem Verschieben des Artikels überprüft und muss mit dem tatsächlichen Ausrüstungslayer des Artikels übereinstimmen. Ein ungeeigneter Gegenstand wird nicht abgeholt.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](DE-UO-Topic-character#uo-equipdressset)

[Charakter](DE-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](DE-UO-Topic-character#uo-equipitems)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](DE-UO-Topic-character#uo-equiplastweapon)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](DE-UO-Topic-character#uo-equipt)

[Charakter](DE-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](DE-UO-Topic-character-Part-2#uo-getequipment)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](DE-UO-Topic-items#uo-getlayer)

[Gegenstände](DE-UO-Topic-items)

Gibt den Equipment-Layer zurück, auf dem sich das Objekt mit ObjID befindet.

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](DE-UO-Topic-world-geometry#uo-getlayercount)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Gibt die Anzahl der statischen Ebenen an der angegebenen Kartenposition (X, Y) in der Welt WorldNum zurück.

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](DE-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Charakter](DE-UO-Topic-character)

Gibt die mobile Statuszeichenfolge mit ObjID zurück.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](DE-UO-Topic-world-geometry#uo-gettilelayer)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](DE-UO-Topic-character-Part-4#uo-objatlayer)

[Charakter](DE-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](DE-UO-Topic-character-Part-4#uo-objatlayerex)

Liest ein Element/Container in der angegebenen Ebene für das angegebene geladene Zeichen.

Gibt die Seriennummer (ID) des Gegenstands zurück, der in der angegebenen Schicht des angegebenen Mobiltelefons ausgerüstet ist.

<a id="api-uo-setdress"></a>
### [UO.SetDress](DE-UO-Topic-character-Part-4#uo-setdress)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](DE-UO-Topic-character-Part-4#uo-setdressspeed)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](DE-UO-Topic-character-Part-5#uo-undress)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](DE-UO-Topic-character-Part-5#uo-unequip)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](DE-UO-Topic-character-Part-5#uo-unequipitems)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](DE-UO-Topic-character-Part-5#uo-unsetdress)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](DE-UO-Topic-character-Part-5#uo-wearitem)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
