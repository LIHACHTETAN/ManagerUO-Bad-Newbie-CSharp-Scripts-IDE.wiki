[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Tiempo de ejecución API - Operaciones del equipo

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-dress"></a>
### [UO.Dress](ES-API-UO-Dress)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](ES-API-UO-DressSavedSet)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](ES-API-UO-DressSpeed)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](ES-API-UO-Equip)

[Personaje](ES-UO-Topic-character)

La capa se verifica antes de mover el artículo y debe coincidir con la capa de equipo real del artículo. No se recogerá un objeto inadecuado.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](ES-API-UO-EquipDressSet)

[Personaje](ES-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](ES-API-UO-EquipItems)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](ES-API-UO-EquipLastWeapon)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](ES-API-UO-EquipT)

[Personaje](ES-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](ES-API-UO-GetEquipment)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](ES-API-UO-GetLayer)

[Objetos](ES-UO-Topic-items)

Devuelve la capa de equipo en la que se encuentra el objeto con ObjID.

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](ES-API-UO-GetLayerCount)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Devuelve el número de capas estáticas en la posición del mapa especificada ( X , Y ) en el mundo WorldNum.

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](ES-API-UO-GetPlayerStatusText)

[Personaje](ES-UO-Topic-character)

Devuelve la cadena de estado del móvil con ObjID.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](ES-API-UO-GetTileLayer)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](ES-API-UO-ObjAtLayer)

[Personaje](ES-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](ES-API-UO-ObjAtLayerEx)

Lee un elemento/contenedor en la capa especificada para el carácter cargado especificado.

Devuelve el número de serie (ID) del artículo equipado en la capa especificada del móvil dado.

<a id="api-uo-setdress"></a>
### [UO.SetDress](ES-API-UO-SetDress)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](ES-API-UO-SetDressSpeed)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](ES-API-UO-Undress)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](ES-API-UO-Unequip)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](ES-API-UO-UnequipItems)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](ES-API-UO-UnsetDress)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](ES-API-UO-WearItem)

[Personaje](ES-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
