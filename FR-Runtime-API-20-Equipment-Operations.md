[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API - Opérations sur l'équipement

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-dress"></a>
### [UO.Dress](FR-UO-Topic-character#uo-dress)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](FR-UO-Topic-character#uo-dresssavedset)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](FR-UO-Topic-character#uo-dressspeed)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](FR-UO-Topic-character#uo-equip)

[Personnage](FR-UO-Topic-character)

La couche est vérifiée avant de déplacer l'élément et doit correspondre à la couche d'équipement réelle de l'élément. Un objet inadapté ne sera pas récupéré.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](FR-UO-Topic-character#uo-equipdressset)

[Personnage](FR-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](FR-UO-Topic-character#uo-equipitems)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](FR-UO-Topic-character#uo-equiplastweapon)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](FR-UO-Topic-character#uo-equipt)

[Personnage](FR-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](FR-UO-Topic-character-Part-2#uo-getequipment)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](FR-UO-Topic-items#uo-getlayer)

[Objets](FR-UO-Topic-items)

Renvoie la couche d'équipement sur laquelle se trouve l'objet avec ObjID.

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](FR-UO-Topic-world-geometry#uo-getlayercount)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Renvoie le nombre de couches statiques à la position spécifiée sur la carte ( X , Y ) dans le monde WorldNum .

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](FR-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Personnage](FR-UO-Topic-character)

Renvoie la chaîne d'état mobile avec ObjID.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](FR-UO-Topic-world-geometry#uo-gettilelayer)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](FR-UO-Topic-character-Part-4#uo-objatlayer)

[Personnage](FR-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](FR-UO-Topic-character-Part-4#uo-objatlayerex)

Lit un élément/conteneur dans le calque spécifié pour le caractère chargé spécifié.

Renvoie le numéro de série (ID) de l'élément équipé dans la couche spécifiée du mobile donné.

<a id="api-uo-setdress"></a>
### [UO.SetDress](FR-UO-Topic-character-Part-4#uo-setdress)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](FR-UO-Topic-character-Part-4#uo-setdressspeed)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](FR-UO-Topic-character-Part-5#uo-undress)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](FR-UO-Topic-character-Part-5#uo-unequip)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](FR-UO-Topic-character-Part-5#uo-unequipitems)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](FR-UO-Topic-character-Part-5#uo-unsetdress)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](FR-UO-Topic-character-Part-5#uo-wearitem)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
