[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Tiempo de ejecución API - Operaciones del equipo

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-dress"></a>
### [UO.Dress](ES-UO-Topic-character#uo-dress)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](ES-UO-Topic-character#uo-dresssavedset)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](ES-UO-Topic-character#uo-dressspeed)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](ES-UO-Topic-character#uo-equip)

[Personaje](ES-UO-Topic-character)

La capa se verifica antes de mover el artículo y debe coincidir con la capa de equipo real del artículo. No se recogerá un objeto inadecuado.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](ES-UO-Topic-character#uo-equipdressset)

[Personaje](ES-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](ES-UO-Topic-character#uo-equipitems)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](ES-UO-Topic-character#uo-equiplastweapon)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](ES-UO-Topic-character#uo-equipt)

[Personaje](ES-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](ES-UO-Topic-character-Part-2#uo-getequipment)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](ES-UO-Topic-items#uo-getlayer)

[Objetos](ES-UO-Topic-items)

Devuelve la capa de equipo en la que se encuentra el objeto con ObjID.

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](ES-UO-Topic-world-geometry#uo-getlayercount)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Devuelve el número de capas estáticas en la posición del mapa especificada ( X , Y ) en el mundo WorldNum.

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](ES-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Personaje](ES-UO-Topic-character)

Devuelve la cadena de estado del móvil con ObjID.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](ES-UO-Topic-world-geometry#uo-gettilelayer)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](ES-UO-Topic-character-Part-4#uo-objatlayer)

[Personaje](ES-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](ES-UO-Topic-character-Part-4#uo-objatlayerex)

Lee un elemento/contenedor en la capa especificada para el carácter cargado especificado.

Devuelve el número de serie (ID) del artículo equipado en la capa especificada del móvil dado.

<a id="api-uo-setdress"></a>
### [UO.SetDress](ES-UO-Topic-character-Part-4#uo-setdress)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](ES-UO-Topic-character-Part-4#uo-setdressspeed)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](ES-UO-Topic-character-Part-5#uo-undress)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](ES-UO-Topic-character-Part-5#uo-unequip)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](ES-UO-Topic-character-Part-5#uo-unequipitems)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](ES-UO-Topic-character-Part-5#uo-unsetdress)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](ES-UO-Topic-character-Part-5#uo-wearitem)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
