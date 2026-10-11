[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Laufzeit API – Geräteoperationen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-dress"></a>
### [UO.Dress](DE-API-UO-Dress)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](DE-API-UO-DressSavedSet)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](DE-API-UO-DressSpeed)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](DE-API-UO-Equip)

[Charakter](DE-UO-Topic-character)

Der Layer wird vor dem Verschieben des Artikels überprüft und muss mit dem tatsächlichen Ausrüstungslayer des Artikels übereinstimmen. Ein ungeeigneter Gegenstand wird nicht abgeholt.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](DE-API-UO-EquipDressSet)

[Charakter](DE-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](DE-API-UO-EquipItems)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](DE-API-UO-EquipLastWeapon)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](DE-API-UO-EquipT)

[Charakter](DE-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](DE-API-UO-GetEquipment)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](DE-API-UO-GetLayer)

[Gegenstände](DE-UO-Topic-items)

Gibt den Equipment-Layer zurück, auf dem sich das Objekt mit ObjID befindet.

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](DE-API-UO-GetLayerCount)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Gibt die Anzahl der statischen Ebenen an der angegebenen Kartenposition (X, Y) in der Welt WorldNum zurück.

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](DE-API-UO-GetPlayerStatusText)

[Charakter](DE-UO-Topic-character)

Gibt die mobile Statuszeichenfolge mit ObjID zurück.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](DE-API-UO-GetTileLayer)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](DE-API-UO-ObjAtLayer)

[Charakter](DE-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](DE-API-UO-ObjAtLayerEx)

Liest ein Element/Container in der angegebenen Ebene für das angegebene geladene Zeichen.

Gibt die Seriennummer (ID) des Gegenstands zurück, der in der angegebenen Schicht des angegebenen Mobiltelefons ausgerüstet ist.

<a id="api-uo-setdress"></a>
### [UO.SetDress](DE-API-UO-SetDress)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](DE-API-UO-SetDressSpeed)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](DE-API-UO-Undress)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](DE-API-UO-Unequip)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](DE-API-UO-UnequipItems)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](DE-API-UO-UnsetDress)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](DE-API-UO-WearItem)

[Charakter](DE-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
