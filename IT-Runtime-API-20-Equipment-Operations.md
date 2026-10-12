[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API - Operazioni sull'attrezzatura

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-dress"></a>
### [UO.Dress](IT-UO-Topic-character#uo-dress)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](IT-UO-Topic-character#uo-equip)

[Carattere](IT-UO-Topic-character)

Il livello viene controllato prima di spostare l'oggetto e deve corrispondere al livello effettivo dell'attrezzatura dell'articolo. Un oggetto non idoneo non verrà ritirato.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](IT-UO-Topic-character#uo-equipdressset)

[Carattere](IT-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](IT-UO-Topic-character#uo-equipitems)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](IT-UO-Topic-character#uo-equiplastweapon)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](IT-UO-Topic-character#uo-equipt)

[Carattere](IT-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](IT-UO-Topic-character-Part-2#uo-getequipment)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](IT-UO-Topic-items#uo-getlayer)

[Oggetti](IT-UO-Topic-items)

Restituisce il livello dell'apparecchiatura su cui si trova l'oggetto con ObjID.

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](IT-UO-Topic-world-geometry#uo-getlayercount)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Restituisce il numero di livelli statici nella posizione della mappa specificata ( X , Y ) nel mondo WorldNum .

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](IT-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Carattere](IT-UO-Topic-character)

Restituisce la stringa di stato del dispositivo mobile con ObjID.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](IT-UO-Topic-world-geometry#uo-gettilelayer)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](IT-UO-Topic-character-Part-4#uo-objatlayer)

[Carattere](IT-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-4#uo-objatlayerex)

Legge un elemento/contenitore nel livello specificato per il carattere caricato specificato.

Restituisce il numero di serie (ID) dell'articolo equipaggiato nel livello specificato del cellulare specificato.

<a id="api-uo-setdress"></a>
### [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](IT-UO-Topic-character-Part-4#uo-setdressspeed)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](IT-UO-Topic-character-Part-5#uo-undress)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](IT-UO-Topic-character-Part-5#uo-unequip)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](IT-UO-Topic-character-Part-5#uo-unequipitems)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](IT-UO-Topic-character-Part-5#uo-unsetdress)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](IT-UO-Topic-character-Part-5#uo-wearitem)

[Carattere](IT-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
