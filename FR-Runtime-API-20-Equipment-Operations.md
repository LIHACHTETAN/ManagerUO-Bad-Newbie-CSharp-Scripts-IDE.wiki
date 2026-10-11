[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API - Opérations sur l'équipement

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-dress"></a>
### [UO.Dress](FR-API-UO-Dress)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](FR-API-UO-DressSavedSet)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](FR-API-UO-DressSpeed)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equip"></a>
### [UO.Equip](FR-API-UO-Equip)

[Personnage](FR-UO-Topic-character)

La couche est vérifiée avant de déplacer l'élément et doit correspondre à la couche d'équipement réelle de l'élément. Un objet inadapté ne sera pas récupéré.

<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](FR-API-UO-EquipDressSet)

[Personnage](FR-UO-Topic-character)

Applies the saved compatibility dress set using the current C# equip route and configured dress speed. The command no longer returns unconditional `true` when no dress set exists.

<a id="api-uo-equipitems"></a>
### [UO.EquipItems](FR-API-UO-EquipItems)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](FR-API-UO-EquipLastWeapon)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-equipt"></a>
### [UO.EquipT](FR-API-UO-EquipT)

[Personnage](FR-UO-Topic-character)

Finds the first matching item type in the backpack and equips it. With a named/string layer the general C# overload performs the action and returns Unit. With two exact int arguments the legacy Equipt compatibility overload returns 1 on successful equip and 0 when no item is found or equip fails.

<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](FR-API-UO-GetEquipment)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getlayer"></a>
### [UO.GetLayer](FR-API-UO-GetLayer)

[Objets](FR-UO-Topic-items)

Renvoie la couche d'équipement sur laquelle se trouve l'objet avec ObjID.

<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](FR-API-UO-GetLayerCount)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Renvoie le nombre de couches statiques à la position spécifiée sur la carte ( X , Y ) dans le monde WorldNum .

<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](FR-API-UO-GetPlayerStatusText)

[Personnage](FR-UO-Topic-character)

Renvoie la chaîne d'état mobile avec ObjID.

<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](FR-API-UO-GetTileLayer)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](FR-API-UO-ObjAtLayer)

[Personnage](FR-UO-Topic-character)

Looks up the item occupying the requested equipment layer. The direct C# compatibility return is deliberately dynamic: 0 when empty, otherwise a hex serial string.

<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](FR-API-UO-ObjAtLayerEx)

Lit un élément/conteneur dans le calque spécifié pour le caractère chargé spécifié.

Renvoie le numéro de série (ID) de l'élément équipé dans la couche spécifiée du mobile donné.

<a id="api-uo-setdress"></a>
### [UO.SetDress](FR-API-UO-SetDress)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](FR-API-UO-SetDressSpeed)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-undress"></a>
### [UO.Undress](FR-API-UO-Undress)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequip"></a>
### [UO.Unequip](FR-API-UO-Unequip)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](FR-API-UO-UnequipItems)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](FR-API-UO-UnsetDress)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-wearitem"></a>
### [UO.WearItem](FR-API-UO-WearItem)

[Personnage](FR-UO-Topic-character)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.
